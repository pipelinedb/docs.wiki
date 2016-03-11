```
sudo yum -y update
sudo rpm -ivh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
sudo yum -y install git gcc gcc-c++ readline-devel flex bison zlib-devel check python-pip postgresql-devel python-devel
git clone https://github.com/pipelinedb/pipelinedb.git
cd pipelinedb
./configure CFLAGS="-g -O0" --enable-cassert --prefix=<pipeline_path>
make
make install
export PATH=<pipeline_path>/bin:$PATH
make boostrap
```