See also LogFormat in documentation of proftpd

## Short format :
* A : mod_auth.anon-passwd
* a : remote ip address
* b : session transfer bytes for RETR or STOR, file size for DELE
* c : connection class or '-'
* d : directory
* D : current working directory
* E : get disconnect reason
* f : filename
* F : ???
* G : session group or '-'
* H : server address
* h : session remote name
* I : session total raw in
* J : user password or '(hidden)' if session.hide_password
* L : session local address
* l : mod_indent.rfc1413-ident
* m : ???
* O : session total raw out
* P : session pid
* p : main server port
* r : like J
* s : response code
* S : response message
* T : transfer duration
* U : user login (mod_auth.orig-user)
* u : session user
* V : session local address
* v : server name
* w : mod_core.rnfr-path

For more informations see : contrib/mod_sql.c in function resolve_short_tag from proftpd