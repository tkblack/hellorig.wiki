**Ubuntu 16.04 LTS**

```
sudo apt install git build-essential gcc g++ cmake libuv1-dev libmicrohttpd-dev libssl-dev   
git clone https://github.com/tkblack/hellorig.git   
cd hellorig     
mkdir build && cd build    
cmake ..    
make 
```

### Additional CMake options
* -DWITH_LIBCPUID=OFF Disable libcpuid. Auto configuration of CPU after this will be very limited.
* -DWITH_HTTPD=ON Build with built in http server and API.
* -DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a Use static libuv version.