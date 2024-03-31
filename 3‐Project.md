# Network Storage Project 

Your team's job is to **deploy a service** (like Apache, IIS, mysql, Exchange ...) that **uses** a remote file system for its storage.  You can use a Distributed File System or a Centralized/Shared File System.

Pick a topic and teammates today, and begin researching and integrating.  You will be demoing this project in much the same manner as you did for Network Management and Docker.

Here are a few references to stimulate topic discovery:  
* https://en.wikipedia.org/wiki/Comparison_of_distributed_file_systems
* https://en.wikipedia.org/wiki/Network_File_System
* https://en.wikipedia.org/wiki/Server_Message_Block
* [http://www.pnfs.com/Google Cloud StorageGoogle Cloud Storage](http://www.pnfs.com/)
* https://www.certdepot.net/rhel7-configure-iscsi-target-initiator-persistently/
* http://www.techrepublic.com/blog/10-things/10-open-source-storage-solutions-that-might-be-perfect-for-your-company/

***

## Constraints:

A simple Windows SMB or DFS File share for user directories or profiles on Server 2019 is not what we are after

If vcenter2.cyber.local solution does not work, then team needs to re-assess project topic/scope or create local VM non-vcenter setup


***

## Requirements:

1.)  Pick a topic that meets the constraints criteria (see rubric). If you are in doubt, ask the instructor.

2.)  Develop a presentation that contains:

* An overview with a high level architecture drawing
* Description of the major components
* Clear description of the use case and the test for the use case (i.e. Test Script)
* Conclusion stating pros and cons and a description of the level of difficulty
* Professionally delivered
* It’s own slide deck, included with overall documentation
* Can include within video recording

3.)  Demo as a team recording

* The demonstrators should orient the audience, and discuss and demonstrate their use case "live"
* Demonstration includes the Test Script as realistic and live test procedure
* Team Members have equal time within the recording
* Provide a shared link to team’s demonstration video 

4.)  Build Docs and Reflection

* Provide a shared GitHub link to your detailed build instructions, make sure you have a brief test script to guide you in your demonstration.  For guidance, see the example in the Appendix.here is the one created for GlusterFS:[GlusterFS-S17](https://docs.google.com/document/d/1wPiMf8K1QqA8AwKV5ZQ9KHDTo98vetb04hXbzuaSLhU/edit?usp=sharing)  (**THIS IS AN EXAMPLE; DO NOT USE GLUSTERFS AS YOUR TOPIC**).  
* You can share your technical documentation for each team member, but your reflections should be your own.


These build instructions should be integrated into your tech-journal and should be professional, have links to configuration files and images/diagrams where appropriate.  This should be a showcase of your work for future employers when you get the inevitable request for your github site or an example of your technical writing.  


***

## Admin notes:


* A base team environment can be available should you need one, consisting of:
* * 2x Windows servers
* * Windows workstation
* * 3x Ubuntu servers
* * * You will note that the Ubuntu systems each have a second unconfigured disk. Other systems can be requested, though not promised.

* _Pro Tip:_ For Windows Servers, highly advise sconfig to turn updates to manual. Otherwise, patching will take some time & storage. 
* It is expected that every team member shares objectives and thus shares effort.
* Instructors will reserve the right to grade individually, if the above becomes an issue

***
***
***

# Group:

### Savannah Ciak and James Nihcolls

# Final Project Github [Here](https://github.com/JNicholls2026/SYS-265-Puppet-Automation-with-OpenAFS/wiki)

### [Notes created for the project](https://docs.google.com/document/d/1YHRQ57ltE4w2cIxBoh0IoCTjGG6ItWMg9dDcs4W9fFg/edit)

# Gameplan:

### Using OpenAFS and Puppet 

OpenAFS:

* OpenAFS provides a distributed file system solution that allows users to store and manage files across multiple servers in a network. This can be useful for various applications and services that require shared file storage across different machines.


Puppet:

* Puppet is a configuration management tool that allows users to automate the deployment, configuration, and management of systems and applications.

### Steps:

**Installation and Configuration:**
Install Puppet on the Puppet master server and Puppet agent nodes according to system's requirements. ( Follow the official Puppet documentation for installation instructions.) 
Install OpenAFS on the systems, ensuring that the necessary client components are installed to access AFS volumes


**Puppet Module Development:**
Develop Puppet modules to manage configurations, packages, services, and other resources on your systems.
Ensure that your Puppet modules are compatible with the file paths and configurations used by OpenAFS. You may need to adjust file paths or permissions to accommodate OpenAFS.


**File Management:**
Configure Puppet to manage files and directories that reside on AFS volumes. Puppet should be able to create, modify, and delete files as needed.
Test file management operations to ensure they behave as expected when interacting with OpenAFS.


Package Management:
Utilize Puppet to install, upgrade, or remove packages on your systems, taking into account any dependencies or conflicts related to OpenAFS.
Test package management operations to ensure they work correctly in conjunction with OpenAFS.


Service Management:
Configure Puppet to manage services that depend on OpenAFS, such as AFS client services or applications that utilize AFS volumes.
Ensure that Puppet can start, stop, and manage the status of services associated with OpenAFS.


Testing and Validation:
Test your Puppet configurations thoroughly to ensure they work as expected on systems using OpenAFS.
Validate that Puppet can manage files, packages, and services without causing conflicts or issues with OpenAFS functionality.
Verify that changes made by Puppet are properly applied and do not disrupt access to AFS volumes.


Monitoring and Maintenance:
Implement monitoring to track Puppet-managed configurations and detect any issues that may arise.
Regularly maintain and update your Puppet configurations to ensure they remain compatible with changes to OpenAFS or other system components.

