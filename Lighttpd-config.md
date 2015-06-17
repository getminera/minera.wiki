To take the full advantage of your Minera system you should check you have the correct Lighttpd conf (if you are on a Default Minera system).
This is the offical Minera config file for Lighttpd with everything to enable compression:

	server.modules = (
		"mod_access",
		"mod_alias",
		"mod_compress",
	 	"mod_redirect",
	)
	
	server.document-root        = "/var/www"
	server.upload-dirs          = ( "/var/cache/lighttpd/uploads" )
	server.errorlog             = "/var/log/lighttpd/error.log"
	server.pid-file             = "/var/run/lighttpd.pid"
	server.username             = "www-data"
	server.groupname            = "www-data"
	server.port                 = 80
	
	index-file.names            = ( "index.php", "index.html", "index.lighttpd.html" )
	url.access-deny             = ( "~", ".inc" )
	static-file.exclude-extensions = ( ".php", ".pl", ".fcgi" )
	
	compress.cache-dir          = "/var/cache/lighttpd/compress/"
	compress.filetype = (
	    "application/atom+xml",
	    "application/javascript",
	    "application/json",
	    "application/ld+json",
	    "application/manifest+json",
	    "application/rdf+xml",
	    "application/rss+xml",
	    "application/schema+json",
	    "application/vnd.geo+json",
	    "application/vnd.ms-fontobject",
	    "application/x-font-ttf",
	    "application/x-javascript",
	    "application/x-web-app-manifest+json",
	    "application/xhtml+xml",
	    "application/xml",
	    "font/eot",
	    "font/opentype",
	    "image/bmp",
	    "image/svg+xml",
	    "image/vnd.microsoft.icon",
	    "image/x-icon",
	    "text/cache-manifest",
	    "text/css",
	    "text/html",
	    "text/javascript",
	    "text/plain",
	    "text/vcard",
	    "text/vnd.rim.location.xloc",
	    "text/vtt",
	    "text/x-component",
	    "text/x-cross-domain-policy",
	    "text/xml",
	)
	
	# default listening port for IPv6 falls back to the IPv4 port
	include_shell "/usr/share/lighttpd/use-ipv6.pl " + server.port
	include_shell "/usr/share/lighttpd/create-mime.assign.pl"
	include_shell "/usr/share/lighttpd/include-conf-enabled.pl"