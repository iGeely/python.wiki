# Download the source code:
https://www.jianshu.com/p/5380aad346e4

%wget https://www.python.org/ftp/python/3.7.4/Python-3.7.4.tar.xz

# Comile and install
$tar -xf Python-3.7.4.tar.xz

$./configure --with-threads --enable-shared--enable-universalsdk --prefix=/usr/local

$make -j4

# move *so
More details in the link above.