Tasks can be added to SHTask via shell, below is an example using a POST request.

```shell
#!/bin/sh

id=$[ ( $RANDOM % 400 )  + 1 ]

curl --dump-header headers --data "user=user&password=password" http://yoursite.com/tasks/admin/login.php
curl -b headers --data "id=$id&content=$1&duedate=$2" http://yoursite.com/tasks/admin/actions/add.php > /dev/null 2>&
```