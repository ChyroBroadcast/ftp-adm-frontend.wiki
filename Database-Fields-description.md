Tables
======

Address                 
-------
 * title : free name for the entry, provided by the Customer
 * street : street number and name
 * zip_code : ZIP code
 * city : City
 * country : Country
 * phone : Phone number
 * iban : IBAN number for site (customer or office)
 * vat_number : VAT number for site (customer or office)

Customer 
--------
 * name : unique name for customer, provided by Qlowd
 * total_space : storage quota (user allocated? There is no enforcement of this limit)
 * used_space : currently used storage space
 * max_monthly_space : highest storage usage reached this month (for billing)
 * price : price per 10TB used
 * path : unique path for Customer (each Customer has one unique home folder in the storage space)
 * url : unique url identifying Customer's vhost (in the form <customer>.qlowd.io)


FtpUser
-------
 * uid : unused, at this point all users share the same id
 * gid : unused, at this point all users share the same id
 * shell : unused, at this moment there is no use for this
 * access : 
  - 'none': the user has no access, 
  - 'read': the user has read-only (download only) access
  - 'write':the user has write-only (upload only) access
  - 'read_write': the user can both upload and download
 * chroot : if set, the user is chrooted in his home folder (can't go elsewhere)
 * homedirectory : user home folder relative to Customer.path. Can be shared among several users from the same Customer.

User
----
 * customer : Customer user is attached to. 
 * login : user login, unique for a given Customer
 * mail : user email address
 * phone : user phone number
 * fullname : user full name
 * password : user encrypted password
 * access : boolean, allows access to the web UI (unused at the moment)
 * is_active : boolean, if true the user account is enabled
 * is_admin : boolean, true if the user can modify Customer preferences and create users

FtpXferLog              
----------

 * username : Concatenation of Customer.name/User.login
 * filename : truncated path of uploaded/downloaded files relative to Customer.path 
 * filesize : file size in bytes  
 * ip : IP address from which the file was uploaded/downloaded
 * action : FTP command emitted: MKDIR, RMDIR, RETR, STOR, DELE.
 * duration : duration of transfert  
 * logtime : timestamp of end of transfert
 * success : boolean
 * sync_status : ?
