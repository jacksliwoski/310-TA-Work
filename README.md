# Week 2 | Man in the Middle | GNS3 Virtualized Lab Version

Networking plays a pivotal role in the field of cybersecurity, serving as both a critical component and a potential vulnerability. The interconnected nature of modern computer systems underscores the importance of robust networking practices to ensure the integrity, confidentiality, and availability of sensitive information. Cybersecurity professionals heavily rely on network architecture to implement effective defense mechanisms, such as firewalls, intrusion detection and prevention systems, and virtual private networks, to safeguard against unauthorized access and malicious activities. A well-designed and secure network infrastructure enables efficient monitoring and timely response to potential threats, contributing to the overall resilience of an organization's cybersecurity posture. Collaboration and information sharing within the cybersecurity community also heavily depend on effective networking, as it facilitates the dissemination of threat intelligence and the implementation of collective defense strategies. In essence, the strength of cybersecurity measures is intricately linked to the robustness of networking protocols and practices.

## Part 1: Environment Setup

This lab runs inside a GNS3 virtual network. Follow these steps to import and start the environment:

1. **Import the GNS3 VM**: Open VirtualBox and go to **File > Import Appliance**. Select the `GNS3 VM.ova` file and follow the prompts to finish the import. 
2. **Import Lab Nodes**: In VirtualBox, go to **File > Import Appliance** again. Import both `Attacker.ova` and `Victim.ova`.
3. **Load the Project**: Open the GNS3 application. Go to **File > Open Project** and select the `.gns3` file from your unzipped lab folder.
4. **Start the Lab**: Click the green **Play** button in the GNS3 toolbar to power on the NAT gateway, switch, and both Ubuntu nodes.
5. **Identify the Attacker IP**: On the **Attacker** node, go to **Settings > Network > Wired** and click the gear icon to find the IP address (typically `192.168.122.x`).
6. **Identify the Victim IP**: Repeat the same step on the **Victim** node to identify its IP address. You will need this for the attack.

## Part 2: Begin ARP Spoofing

In this virtualized environment, the attack is performed entirely from the **Attacker** Ubuntu node using Bettercap. This machine also hosts the target web application.

1. **Start the Web Application**: Open a terminal on the **Attacker** node and run the following commands to start the Docker containers:
```bash
   cd uw-cybersec-huskey-manager
   sudo docker compose up –build
```

## Part 3: Wireshark

Now that we have performed our man-in-the-middle attack, we can view all of our victim's network traffic. To do this we will be utilizing [Wireshark](https://www.wireshark.org/), a network traffic analysis tool. Wireshark can allow anyone to view the packets moving across our network. This can pose a serious issue when a web application is not properly utilizing cryptography, allowing any script kiddie to easily view our sensitive data.



### Instructions:

1. Download Wireshark [here](https://www.wireshark.org/).

2. Once Wireshark is installed, open the application and select the appropriate network, “Wi-Fi: en0”. Wireshark will now quickly populate with all network packets being sent to and from your phone

3. Start Docker on your computer.

4. On your phone’s browser, enter:
   `http://[computer IP address]:80`

   Replace [computer IP address] with your computer’s IP address from earlier. For example, if the computer's IP address is `193.167.0.101`, you would enter:
   `http://193.167.0.101:80`.You should now see the web app login page on your phone. Use the login credentials from the previous lab to login to the web app.
   
5. Once you have done so, click the red button at the top of Wireshark to stop recording your network traffic.

    ![Stop wireshark](/lab-writeup-imgs/stop_wireshark.png)



6. In the text field at the top of the application, you will see "Apply a display filter", this is where you can set filters to easily sort through your traffic.

    ![Highlighted filter bar](/lab-writeup-imgs/wireshark_filter_bar.png)



    The easiest way to begin filtering through traffic is to select any packet in wireshark, right-click the attribute of interest, and Apply as Filter. We can change the value of that filter later, but this way we can ensure we have proper syntax for filtering in wireshark. Below is an example of us applying the source address as our filter:



    ![Applying source filter](/lab-writeup-imgs/apply_src_filter.png)

7. We can now edit the filter to match the source IP address with our phones we were ARP spoofing:

    ![Editing filter](/lab-writeup-imgs/edit_filter.png)

8. Now that we are filtering to see traffic from our phone's IP address, let's also sort the packets by protocol. We know that our phone is connected to the unencrypted site of HTTP, so we can look for packets that used that protocol:

    ![Sorting by protocol](/lab-writeup-imgs/sort_protocol.png)

9. Look through these packets and see what information you can gather. Below we can see a packet using the POST header to login. Upon further inspection we can see the our login credentials in clear text!

    ![Login credentials](/lab-writeup-imgs/login_credentials.png)

## For Credit

Congratulations on performing your first man-in-the-middle attack. This means that you are officially an iSchool script kiddie (you can update your LinkedIn accordingly :) ). For this lab write up, please use the template found on the canvas page following the rubric listed for the assignment. At the top of the writeup include the names of the people you worked with to complete this lab.
