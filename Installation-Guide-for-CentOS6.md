# Install repo + util
Assuming CentOS was installed using _minimum install_. Needs `wget`, `git`, `EPEL`, and `gcc` v4.8+ (needed by `node` v4.4.5 and provided by `devtoolset-2`)
```bash
yum -y install wget git
yum -y install http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm

wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo
yum install devtoolset-2-gcc devtoolset-2-binutils devtoolset-2-gcc-c++
scl enable devtoolset-2 bash
```

# Install JDK, maven
Either `openjdk` + `openjdk-devel` (1.8) or Orecle's equivalent would work.
```bash
yum -y install java-1.8.0-openjdk java-1.8.0-openjdk-devel
wget http://mirror.olnevhost.net/pub/apache/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz
tar -xf apache-maven-3.0.5-bin.tar.gz
mv apache-maven-3.0.5 /usr/local/maven
cat << "EOF" > /etc/profile.d/maven.sh
export M2_HOME=/usr/local/maven
export PATH=${M2_HOME}/bin:${PATH}
EOF
source /etc/profile.d/maven.sh
```
# Install nodejs + npm
Policynet was tested and works with `node` v4.4.5 and `npm` v2.15.5
```bash
yum -y install npm
npm install -g n
n lts
```
# install Python, pip, virtualenv
PolicyNet ruleset parser requires `python` v2.7+.
```bash
wget https://www.python.org/ftp/python/2.7.11/Python-2.7.11.tgz
tar -xf Python-2.7.11.tgz
cd Python-2.7.11
./configure
make && make install
python2.7 -m ensurepip
pip install --upgrade pip
pip install virtualenv
```
Alternatively, use `python` v3.5.
```bash
wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz
tar -xf Python-3.5.2.tgz
cd Python-3.5.2.tgz
./configure
make && make install
python3.5 -m ensurepip
pip install --upgrade pip
pip install virtualenv
```

# install Neo4J
Neo4J can be memory hungry. You should optimize the `dbms.memory.heap.initial_size` and `dbms.memory.heap.max_size` for your system configuration. See Neo4J's [operations manual](https://neo4j.com/docs/operations-manual/current "neo4j operations manual") for more details. The configuration here assumes the system is dedicated to the PolicyNet application and its databases and has 24GB of RAM.
```bash
wget -O neo4j.tar.gz http://neo4j.com/artifact.php?name=neo4j-community-3.0.3-unix.tar.gz
tar -xf neo4j.tar.gz
mv neo4j-community-3.0.3/ /opt/
echo "dbms.memory.heap.initial_size=10000
dbms.memory.heap.max_size=10000" >> /opt/neo4j-community-3.0.3/conf/neo4j.conf
```
Disable neo4j authentication due to lack of proper support. Beware of the security implication here.
```bash
sed -i "s|#dbms.security.auth_enabled=false|dbms.security.auth_enabled=false|" /opt/neo4j-community-3.0.3/conf/neo4j.conf
```
Start Neo4J
```bash
/opt/neo4j-community-3.0.3/bin/neo4j start
```

# install Elastic
Elastic can also be memory hungry. You should optimize the `ES_HEAP_SIZE` for your system configuration. See Elastic's [documentation](https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html "elastic documentation") for more details.
```bash
yum -y install https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/rpm/elasticsearch/2.3.3/elasticsearch-2.3.3.rpm
cp /etc/elasticsearch/elasticsearch.yml /etc/elasticsearch/elasticsearch.yml.rpmsave
cat << EOF > /etc/elasticsearch/elasticsearch.yml
cluster.name: es_cluster
threadpool.bulk.queue_size: 500
node.name: "es_1"
http.max_content_length: 1000mb
EOF

cp /etc/sysconfig/elasticsearch /etc/sysconfig/elasticsearch.rpmsave
sed -i "s|#ES_HEAP_SIZE=2g|ES_HEAP_SIZE=8g|" /etc/sysconfig/elasticsearch
chkconfig elasticsearch on
service elasticsearch start
```
# install PostgreSQL
Install `PostgreSQL` v9.4+, instead of the v8.4 included in the default CentOS repository. Here the authentication method is changed from `ident` to `trust`. See PostgreSQL's [documentation](https://www.postgresql.org/docs/9.4/static/auth-methods.html "PostgreSQL documentation") for more details.
```bash
echo exclude=postgresql* >> /etc/yum.repos.d/CentOS-Base.repo
yum -y install http://yum.postgresql.org/9.5/redhat/rhel-7-x86_64/pgdg-redhat95-9.5-2.noarch.rpm
yum -y install postgresql95-server postgresql95-contrib postgresql95-devel postgresql95
service postgresql-9.5 initdb
sed -i "s|host    all             all             127.0.0.1/32            ident|host    all             all             127.0.0.1/32            trust|" /var/lib/pgsql/9.5/data/pg_hba.conf
sed -i "s|host    all             all             ::1/128                 ident|host    all             all             ::1/128                 trust|" /var/lib/pgsql/9.5/data/pg_hba.conf
chkconfig postgresql-9.5 on
service postgresql-9.5 start
```
Create postgres user with random password.
```bash
u=policynet
p=`< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c${1:-32};echo;`
md5_hash=`echo -n md5;echo -n $p$u | md5sum | cut -d' ' -f1`
su - -c "psql -c \"CREATE USER $u PASSWORD '$md5_hash'\"" postgres
```
Create postgres database
```bash
su - -c "psql -c \"CREATE DATABASE policynet\"" postgres
```
# install policynet
Installation needs to be executed by a non-root for bower. You'll also need a [Sunlight Foundation API Key](http://sunlightfoundation.com/api/accounts/register/ "sunlight foundation api key").
```bash
useradd policynet -d /opt/policynet/ -m
git clone https://github.com/mitre/policynet.git /opt/policynet/policynet
cd /opt/policynet/policynet
cat << EOF > src/server/js/config.js
module.exports = {
    java_home   : process.env.JAVA_HOME || "/usr/lib/jvm/java-1.8.0-openjdk.x86_64/",
    neo4j_url   : 'http://localhost:7474',
    elastic_host: 'localhost:9200',
    sunlightapi : {
        api_key: "#####################################", // Please request your very own api key
        url: "http://congress.api.sunlightfoundation.com",
        bill_search: "/bills/search",
        bill_get: "/bills"
    },
    http_options: {
    },
    commit: "production"
};
EOF

chown -R policynet:policynet /opt/policynet/policynet
runuser policynet -c "/usr/local/bin/npm install"
runuser policynet -c "/usr/local/bin/npm run build-test"

node src/server/import/import.js $u $p policynet
/usr/local/bin/npm run serve
```