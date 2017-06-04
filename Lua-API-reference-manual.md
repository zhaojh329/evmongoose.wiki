# Install lua-ev
## On Ubuntu
	git clone https://github.com/brimworks/lua-ev.git
	cd lua-ev
	cmake .
	make
	sudo mkdir -p /usr/local/lib/lua/5.1
	sudo cp ev.so /usr/local/lib/lua/5.1
	
## On OpenWRT/LEDE
	git clone https://github.com/zhaojh329/lua-ev-openwrt.git
	cp -r lua-ev-openwrt OpenWRTDIR/package/lua-ev
	cd OpenWRTDIR
	make menuconfig
		Languages  --->
		Lua  --->
			<*> lua-ev
	make package/lua-ev/compile V=s
	
# [API for lua-ev](https://github.com/brimworks/lua-ev)

# API for evmongoose
