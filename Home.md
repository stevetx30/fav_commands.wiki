Welcome to the fav_commands wiki!
\Users\\\<username>\SimplicityStudio\v5_workspace\
## Misc
 `scp -i aws_pem_file **path_to_file** the_user@ip_address:`

## Docker
Delete all images with a force
* `docker rmi -f $(docker images -q)`
Print logs with a trail
* `sudo docker logs <conatiner id> -f`

## Wireshark
`tshark -i eth0 -f "tcp port 6000" -w -`
