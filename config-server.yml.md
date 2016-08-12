#config/server.yml

##port
**Default**:
80

**Description**:
This is the port the service will be running on.

##hostname
**Default**:
localhost

**Description**:
This is the host on which the service will be running.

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
Whether or not to output ~~more~~ information, that isn't very useful in most scenarios. This is useful when searching for problems

##cache.enabled
**Default**:
true

**Description**:
This decides whether or not to cache static objects (such as CSS, HTML and alike)

##mysql.enabled
**Default**:
false

**Description**:
Set this to true to enable the MySQL configuration, then use `config/mysql.yml` to configure the connection

##contentMd5
**Default**
true

**Description**
Set this to true to enable the generation of a md5 checksum header

##debug
**Default**
true

**Description**
Set this to true to enable output of debug messages and procedures

##webAddress
**Default**
http://localhost

**Description**
The root URL (Used in redirects)

##logPrefix
**Default**
Web

##gzip
**Default**
true

**Description**
Set this to true to enable gzip compression

##workers
**Default**
1

**Description**
The number of workers that will handle incoming requests. Don't set this to something crazy high, or the program will crash

##disableViews
**Default**
false

**Description**
Set this to true to enable file configuration of views (useful if you only want to rely on code)


#Default server.yml
```yml
contentMd5: true
cache:
  enabled: true
debug: true
webAddress: http://localhost
logPrefix: Web
gzip: true
verbose: true
hostname: localhost
application:
  main: ''
port: 80
preConfigured: true
mysql:
  enabled: false
buffer:
  in: 1048576
  out: 1048576
workers: 1
disableViews: true
```