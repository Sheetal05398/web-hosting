1)First, log in to the AWS Management Console and open the EC2 service.
2) Click Launch Instance, A) select an operating system such as Amazon Linux 2023 or Ubuntu, B) choose an instance type (for example, t2.micro if eligible for Free Tier),C)create or select an existing key pair.
3)In the security group, allow:
4)SSH (Port 22) from your IP address.
5)HTTP (Port 80) from Anywhere (0.0.0.0/0).
6)HTTPS (Port 443) from Anywhere (0.0.0.0/0).
7)Launch the instance and wait until its status becomes Running.
8)Copy the Public IP Address of the EC2 instance.
9)Open a terminal (Linux/macOS) or PowerShell/Git Bash (Windows) and connect using SSH:
   if  you .pem key is saved in Downloads ,enter(cd $env:USERPROFILE\Downloads)
   check your PEM file (dir *.pem)
   copy SSH command from AWS ,for exmple(ssh -i "my-key.pem" ec2-user@123.45.65.234)
   you want to continue connecting (yes/no) yes 
   update Amazon linux (sudo dnf update -y)
   install Apache (sudo dnf install httpd -y)
   start Apache(sudo systemctl start httpd)
   enable Apache (sudo systemctl enable httpd)
   check status(sudo systemctl status httpd)
   
   
   
