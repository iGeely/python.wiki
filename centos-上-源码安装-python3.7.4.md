# Download the source code:
https://www.jianshu.com/p/5380aad346e4

%sudo yum -y groupinstall "Development tools"

%sudo yum -y install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel libffi-devel

%wget https://www.python.org/ftp/python/3.7.4/Python-3.7.4.tar.xz

# Comile and install
$tar -xf Python-3.7.4.tar.xz

$./configure --with-threads --enable-shared--enable-universalsdk --prefix=/usr/local

$make -j4  && make install

# move *so
More details in the link above.