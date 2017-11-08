A penetration test is an authorized controlled attack on a computer system that aims to find security weaknesses, and ways to access data.

An effective penetration test almost always involves one or more skilled hackers, who will attempt to gain access to your systems starting only with what a regular, unauthorized attacker might have. The level of starting access given to the testers and the scope of the test may vary from simply attacking a web application, to getting access to the office building by disguising yourself as maintenance workers, to breaking in during to night.

Reasons why penetration testing is becoming increasingly more important is as follows:
- Providing security personnel with real experience in dealing with intruders.
- Uncovering aspects of security policy that are lacking.
- Providing feedback on the most at risk routes into your system.
- Training developers to make fewer mistakes.

We decided to create a platform where aspiring testers can practice their pentest skills. Some tools that provide similar services already exist, such as:
- vulnhub.com
- pentestit.ru
- hackthebox.eu

In vulnhub, you can download images of virtual machines that are meant to be vulnerable and then try to get into the machine and elevate your privs to highest possible. Remaining two hosts a virtual private network that have various machines in it with different level of difficulties and the purpose here is the same as others, try to breach the network and break into machines. What we are going to do that is different from those examples I mentioned above is that our platform is community driven, utilizing story lines to make it more fun and interesting, and is going to be developed using docker containers which is a hardware independent platform with plenty of built-in features that enables easy control among the devices.

The significance of Docker here is its power of enabling independence between applications and infrastructure. Furthermore, it has thirteen times more faster deployment time, very high portability which enables your app to run on any machine which has Docker and it has built in security capabilities. This part also creates the difference of our project between other existing penetration testing labs and virtual machines, thanks to Docker our pen-test environment and virtual machines on that cloud will have a higher respond rate, they will be easier to configure and it will be easier for people to access and use.