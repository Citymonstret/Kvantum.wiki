#config/server.yml

##port
**Default**:
80

**Description**:
This is the port the service will be running on.

##hostname
**Default**:
127.0.0.1

**Description**:
This is the hostname on which the service will be running.

##buffer.in
**Default**:
1048576

**Description**:
The amount of bytes allocated to the input buffer

##buffer.out
**Default**:
1048576

**Description**:
The amount of bytes allocated to the output buffer

##verbose
**Default**:
false

**Description**:
Whether or not to output debug information, that isn't very useful in most scenarios. This is useful when searching for problems

##ipv4
**Default**:
false

**Description**:
Activating this will make sure that the service is running on ipv4, no matter what

##cache.enabled
**Default**:
true

**Description**:
This decides whether or not to cache static objects (such as CSS, HTML and alike)

##mysql-enabled
**Default**:
false

**Description**:
Set this to true to enable the MySQL configuration, then use `config/mysql.yml` to configure the connection
