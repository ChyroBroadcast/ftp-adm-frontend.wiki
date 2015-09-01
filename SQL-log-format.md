## Short format :
* A : mod_auth.anon-passwd
* a : remote ip address
* b : session transfer bytes for RETR or STOR, file size for DELE
* c : connection class or '-'
* d : directory
* D : current working directory
* E : get disconnect reason

For more informations see : contrib/mod_sql.c in function resolve_short_tag from proftpd