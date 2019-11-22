`cd $HOME`

`FileName='go1.13.4.linux-armv6l.tar.gz'`

`wget https://dl.google.com/go/$FileName`

`sudo tar -C /usr/local -xvf $FileName`

`cat >> ~/.bashrc << 'EOF'`

`export GOPATH=$HOME/go`

`export PATH=/usr/local/go/bin:$PATH:$GOPATH/bin`

`EOF`

`source ~/.bashrc`

`cd`

`mkdir go`

`cd go`

`mkdir src`

`mkdir pkg`

`mkdir bin`