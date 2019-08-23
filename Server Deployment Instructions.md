# Set Up Software on the Server Instance #

These instructions assume that the server runs Ubuntu. Both 32 bit and 64 bit are ok. For now, I am using the latest Java and GlassFish because it gives more control than using the ones from the repos. 

Go to the [JDK download site](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and select the JDK. Accept the license agreement and copy the download URL for the Linux .tar.gz, matching the server architecture (something like http://download.oracle.com/otn-pub/java/jdk/8u31-b13/jdk-8u31-linux-x64.tar.gz).

On the server, 

    sudo apt-get install wget curl unzip libxi6 libxtst6 libxrender1 apparmor-utils
    sudo useradd codecheck
    sudo mkdir /opt/codecheck
    sudo chown codecheck /opt/codecheck
    sudo mkdir /home/codecheck
    sudo chown codecheck /home/codecheck
    
    cd /tmp
    wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u31-b13/jdk-8u31-linux-x64.tar.gz

(substituting the correct download URL)

    wget http://download.java.net/glassfish/4.1/release/glassfish-4.1.zip
    tar xvfz jdk-*-linux-*.tar.gz
    unzip glassfish*.zip
    rm jdk-*-linux-*.tar.gz glassfish-*.zip
    sudo mv jdk1.8.0_* /opt/jdk1.8.0
    sudo mv glassfish4 /opt
    sudo chown -R codecheck /opt/glassfish4/glassfish/domains/domain1

# Add more languages #

If you grade Scala: install it on `/opt/scala`:

    wget http://downloads.typesafe.com/scala/2.11.5/scala-2.11.5.tgz
    tar xvfz scala-*.tgz
    rm scala-*.tgz
    sudo mv scala-* /opt/scala   

substituting version numbers as necessary.

If you grade C++, install it:

    sudo apt-get install g++

If you grade Python, install it:

    sudo apt-get install python3

# Configure the server for uploading Codecheck #

On the server:

    sudo mkdir /home/codecheck
    sudo chown codecheck /home/codecheck
    echo codecheck:secret | sudo chpasswd

On the build machine (where you need to already have a SSH keypair `~/.ssh/id_rsa` / `~/.ssh/id_rsa.pub`):

    ssh-copy-id -i ~/.ssh/id_rsa.pub -p port codecheck@server

Substitute the port number (or omit `-p port for the default port) and the server.

Enter password `secret`

On the server:

    sudo passwd -d codecheck    

# Build and Install Codecheck #

Follow the [Build Instructions](Build). Do this on some machine running Linux or Mac OS X, but not the server(s) on which you will deploy codecheck. Note that you will need GlassFish on the build machine (the libs are needed), but you don't need to start GlassFish if you don't want to test the WAR locally. Once the Ant scripts for the client and server run without error, make sure that

 * `ant`, `jar` is on the `PATH`
 * `GLASSFISH_HOME` is set
 * Your SSH ID is on the server (`ssh-copy-id codecheck@cs123.cs.sjsu.edu`)

Then do this on the build machine:

    cp checker/codecheck.jks instances/ubuntu    
    instances/ubuntu/upload codecheck@cs123.cs.sjsu.edu

where you substitute the appropriate machine name.

# Configure apparmor #

If you run C, Python, etc, you need to configure apparmor on the *server*:

    sudo cp /opt/codecheck/runprog.apparmor /etc/apparmor.d/opt.codecheck.runprog
    sudo apparmor_parser -r /etc/apparmor.d/opt.codecheck.runprog
    sudo aa-enforce /etc/apparmor.d/opt.codecheck.runprog

# Install tmpreaper for cleaning up submissions #

    sudo apt-get install tmpreaper
    sudo vi /etc/tmpreaper.conf

Comment out `SHOWWARNING=true`

Remove the comment at `TMPREAPER_TIME` and set

    TMPREAPER_TIME=30d
    TMPREAPER_DIRS='/home/codecheck/submissions/.'

# Route Port 80 to 8080 #

    sudo iptables -t nat -A PREROUTING -p tcp -m tcp --dport 80 -j REDIRECT --to-ports 8080 
    sudo iptables -t nat -A PREROUTING -p udp -m udp --dport 80 -j REDIRECT --to-ports 8080 

# Start GlassFish and Make it Run on Reboot #

    sudo cp /opt/codecheck/glassfish /etc/init.d
    sudo chmod +x /etc/init.d/glassfish
    sudo update-rc.d glassfish defaults
    sudo /etc/init.d/glassfish start

# Test the Server #

To test that the server works, grab this [zip file](test5.zip) containing these three files:

`student/test.in`

    3
    -3
    0

`student/Numbers.java`

    import java.util.Scanner;
    public class Numbers
    {
       public static void main(String[] args)
       {
          Scanner in = new Scanner(System.in);
          // Read in numbers and print their squares
          // Stop when reading a zero
          ...
          while (...)
          {
             System.out.println("Enter a number, 0 to quit");
             if (...)
                System.out.println("The square is " + n * n);
             ...         
          }
       }
    }

`solution/Numbers.java`

    import java.util.Scanner;
    public class Numbers
    {
       public static void main(String[] args)
       {
          Scanner in = new Scanner(System.in);
          boolean done = false;
          while (!done)
          {
             System.out.println("Enter a number, 0 to quit");
             int n = in.nextInt();
             if (n == 0) done = true;
             else System.out.println("The square is " + n * n);
          }
       }
    }

Point your browser to http://cs123.cs.sjsu.edu/codecheck/static/uploadProblem.html (replacing `cs123.cs.sjsu.edu` with the name of your server), and upload the zip file. Click on the link in the resulting page. If there is no error message, all is well.

Keep the build environment around so you can update your codecheck installation to the latest version when there are bug fixes.
