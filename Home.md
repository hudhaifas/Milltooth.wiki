## 1.1 Abstract

This is a graduation project documentation that describes a software application I have designed for completing the bachelor degree requirements at the faculty of Prince Hussein Ben Abdullah of information technology at Al AlBayt University. The application is called Milltooth.
Milltooth is an application that I have designed to work over mobiles which have Bluetooth facility. The application is designed to allow two mobile devices users to talk with each other over Bluetooth waves.
The idea is new, mobile devices in markets support sending text, graphics, audio, and video over Bluetooth but there is no previous work in interacting with voice over Bluetooth and this is the main goal of my project.
 

## 1.2 Introduction

Mobile technology is becoming more and more popular each day for its simplicity and ease of use; many of modern devices these days support mobile technology mainly in notebook computers and mobile phones devices.
Mobility gives many solutions for difficulties that are related to non mobile technologies (wired technologies) especially coverage and connecting new terminals to a network.
Most people these days have mobile phones with different types and shapes; modern mobiles have the Bluetooth facility which enables people to transfer data over it with no extra charge from the network operator. But yet there is no way that two users can interact in a voice session over Bluetooth and this is the goal that I tried to achieve in my application.
I developed my application which I called Milltooth to enable mobile phones users to talk with each other over Bluetooth. The users must first install Milltooth into their devices to be able to use this facility.
 

1.3 Objectives

My objectives in developing this application are:

1.	Developing an application that enables real tine voice transmission over Bluetooth
2.	Developing an application that can be marketed
3.	Developing an application that meets the modern computer technologies
4.	Reduce phone bills by enabling people in small ranges to contact with each other using Bluetooth waves with no extra fees
5.	Applying theoretical sciences that were learned during study
 

 
2.1 What is Bluetooth?

Bluetooth is a computing and telecommunication industry specification that describes how mobile phones, computers and PDA's can be easily interconnected with each other and with home and business phones and computers using a short wireless connection.

Technical Features

	2.4 GHz ISM Open Band
o	Globally free available frequency
o	79 MHz of spectrum = 79 channels
o	Frequency Hopping & Time Division Duplex (1600 hops/second)
	10-100 Meter Range
o	Class I – 100 meter (300 feet)
o	Class II – 20 meter (60 feet)
o	Class III – 10 meter (30 feet)
	1 Mbps Gross Rate
	Simultaneous Voice/Data Capable

Usage Models
	Headset – hands free cell phone (road, office, car)
	3 in 1 Phone – intercom (no charge), portable phone (fixed line charge),  
                    cellular       Office-->LAN/PSTN 	Home-->PSTN
	Internet Bridge – Network access point, for mobile internet browsing
	Automatic Synchronizer – Background syncs between PC & PDA, Phone & PC.
	Instant Postcard – digital camera send to cell phone
	Interactive Conference – Exchange business cards & data in meetings
	Wireless Workplace – Peripherals connect to your PC or LAN without wires
Future Usage Scenarios
	Home Automation
	Home Entertainment/Games
	Electronic Commerce/M-Commerce
	Industrial Control
	Surveillance
	Access Control
	Location Based Services
	Current Trials: Shopping Malls, Train Stations

2.2 The Bluetooth Specification
Bluetooth Profiles
	Profiles implement usage models
	Profiles will use 1 or more protocols
	Qualification based on set of profiles provided



 

Profiles and Services
	An application that provides a capability to another device, e.g. printing, LAN Access, synchronization, etc.
	Bluetooth profiles define core services
	Programmers can write new services



Fig 2.2 Bluetooth profiles and services
 

2.3	Bluetooth Basics



Fig 2.3 Bluetooth basics


 
 

2.4 Java API for Bluetooth Wireless Technology (JABWT)

JABWT – JSR-82
	Independent of Stack & Radio
	Will Support These Layers:
o	HCI, L2CAP, SDP, RFCOMM, OBEX
	And These Profiles:
o	Generic Access Profile (GAP)
o	Service Discovery Application Profile (SDAP)
o	Serial Port Profile (SPP)
o	Generic Object Exchange Profile (GOEP)
	JABWT provides the following:
o	Register services
o	Discover devices
o	Discover services
o	Establish RFCOMM, L2CAP & OBEX Connections
o	Conduct these activities in a secure fashion
	2 packages:
o	javax.bluetooth (13 classes/interfaces)
o	javax.obex (8 classes)
	Both are optional J2ME packages for  devices based on CLDC
	Both depend on javax.microedition.io



2.5 Bluetooth Control Center (BCC)
	Part of JABWT specification
	No client access to it
	Main purpose – to prevent one application from adversely affecting 
another application
	Handles all security related operations, PIN mgmt for pairing, etc.
	Handles setting & modifying a device’s properties, such as name, list of 
trusted devices, etc.
	Use LocalDevice.getProperty() to retrieve device properties

2.6 Bluetooth Security Levels 
	Only a device is authenticated, not its user
	Bluetooth security not intended to replace other software security 
methods
	Network security still needed to control access to LANs
	Bluetooth wireless technology not built for secure e-commerce 
transactions
	Higher level application security is necessary 
	Discoverable mode and BlueSnarfing
Fig 2.5 JABWT Bluetooth Security requirements









 

 

3.1 System Analysis and Design
This project needs some programming skills and professional work, some of them we learned at university and the rest of them can be found in the out side references and books, all these skills are needed to improve a will designed and programmed edition of this project.

What is J2ME?
Java Platform, Micro Edition or Java ME (formerly referred to as Java 2 Platform, Micro Edition or J2ME), is a collection of Java APIs for the development of software for resource constrained devices such as PDA's, cell phones and other consumer appliances. Java ME is formally a specification, although the term is frequently used to also refer to the runtime implementations of the specification. Java ME was developed under the Java Community Process as JSR 68. The evolution of the platform has abandoned the umbrella Java Specification Request in favor of separate JSR's for the different flavors of Java ME.

Multithreading 
A thread in computer science is short for a thread of execution. Threads are a way for a program to split itself into two or more simultaneously (or pseudo-simultaneously) running tasks. The distinctions between threads and processes differ from one operating system to another, but in general, threads are created and share resources in a different way than processes.
Multiple threads can be executed in parallel on many computer systems. This multithreading generally occurs by time slicing, wherein a single processor switches between different threads--in which case the processing is not literally "simultaneous", for the single processor is only really doing one thing at a time (though this switching can happen so fast as to give the illusion of simultaneity). On a multiprocessor system, threading can be achieved via multiprocessing, wherein different threads can run simultaneously on different processors.

Capture audio and video
The J2ME Wireless Toolkit emulator supports audio and video capture. Audio capture is supported by using the capture capabilities of the system upon which the emulator runs. Video capture is supported by simulating a camera input. 
Midlet
MIDlet is a Java program for embedded devices, more specifically the Java ME virtual machine. Generally, these are games and applications that run on a cell phone.

MIDlets will (should) run on any device that implements Java ME Mobile Information Device Profile. Like all Java programs, MIDlets are "compile once, run anywhere". To write a MIDlet, you can get the Sun Java Wireless Toolkit from the Java website, which is available on several platforms and is completely free.


3.2 Data Collecting
Collecting data for an existing thing is very easy, but the hardest thing is to search for what you want. I have searched more than four months on the Internet, even I have recognized the Google schema in search, but nothing helps, just some forums saying that you can do it.
The data collection phase is the biggest subject in this project; if I want to talk I will never stop.
The first thing is to search for audio capturing system, recording sounds.
The second is to search about the world problem in compatibility.

 

3.3 Requirements
3.3.1 Functional Requirements
1.	Enable two persons to talk over Bluetooth using their mobiles. 
The first functional requirement is the main goal of the application which is to enable two persons to talk over Bluetooth waves using their mobiles without any need or extra fees from the mobile phone operator company.
2.	Use the current technology available of Bluetooth and mobile phones.
The application that I developed doesn’t need special or new technology for it to work; it can operate on current technology by simply install the application into any mobiles that has Bluetooth facility.
3.	Simple of use and user friendly. 
Milltooth is an easy application to use and its user friendly that any person who is used to use mobile phones that have Bluetooth can easily use it.
4.	Continuous allocation
Mobile phones are designed to be mobile, which means that they should continue to operate while they are in movement and they should always be located and this should not affect the functionality of Milltooth. 

       33.2 Non Functional Requirements
1.	Clear voice
      The application should guarantee the voice clarity to both users.
2.	real time response
      The voice that Milltooth application transfers between devices is real time 
      data which means that it is delay and loss sensitive so Milltooth should be 
      real time response application.
3.	Reliability
      The application should be reliable which means that it must function easily 
      and continuously without any interference.

3.4 Time Schedule
Milltooth application took a lot of time to make it ready, most of the time was spent in gathering information because the application idea is new to me and I didn’t have any previous experience in wireless programming before. So developing this application was a completely new thing for me and I took it as a challenge to my programming skills.
I divided the time schedule for Milltooth into four main stages which are:
1.	Gathering information.
Gathering information took 16 weeks and continued with all other stages as new things kept emerging while developing. Gathering information is the largest stage in developing the application because as I mentioned earlier I had no previous experience in wireless programming before start working on Milltooth. So I needed to gather a lot of data to understand the basics of wireless programming, Bluetooth technology, and mobile devices.
2. Analyzing the system and starting in documentation
    Analyzing the system took 4 weeks. After understanding the basics of topics   
          related to developing Milltooth application I started to analyze my project and I 
          pot the headlines to develop it to have an organized and clear plan to work on the 
          project.
3. Implementation	
    Implementing the main issues in Milltooth application took 8 weeks, I used 
    JAVA programming language to implement Milltooth and it was very efficient.
4. Test and Maintenance
     Test and maintenance of Milltooth took 2 weeks to review the entire system and 
            be sure that every thing work well and as expected.

Total 30 weeks (8 months)


3.5 Software Model 

I used two software models in developing Milltooth application which are re-used oriented model and the waterfall model.
I used the re-used oriented model by reusing some of the JAVA code that I got from books and Internet. These codes are the codes that are responsible of Bluetooth connections that I discussed early in chapter two.

       After the requirements became ready and the stages became clear I saw that it’s best to use the Waterfall Model as the main software model for the whole project.

 
Fig 3.1 The Waterfall Model



	Feasibility study

•	Money
For an ordinary student from an ordinary family with no financial support this project was costly. In order to develop this application I had to buy a mobile that has Bluetooth facility which coasted me JD 150.
I also had to buy some Bluetooth wireless devices in order to complete the application.
On the other hand if I can later market this application properly I expect to get some benefits from selling the application.

•	Memory
The program size is 62KB of jar file which is relatively small size that can be easily stored on modern mobiles that most of them have memory cards with at least 32MB.
For system allocation size the program needs for approximately 140KB of free system space for buffering and allocation.
 


 

 

	Installing Milltooth
   Installing Milltooth is relatively an easy operation that doesn’t differ from installing any other mobile phone application and it only requires the phone to be connected to a computer via a wire or wireless connection and install Milltooth.

	Operating Milltooth
After installing Milltooth it will be stored in the application folder in the mobile phone. To run the application we simply choose it from the application folder and operate it. Once Milltooth is started the Bluetooth discovery operation will be turned on and start searching for Bluetooth devices.
If there are any nearby devices exists, a list will appear of these devices. The user then selects one of the discovered devices and chooses the CALL option to initiate the connection.
The remote side will receive a message to accept or reject that connection and it also must have installed Milltooth in order to be able to talk over Bluetooth, other wise the connection will be canceled.

If rejected, the connection will be terminated between the remote and local devices, backing to the list of discovered devices. If the connection is accepted, a message “ANSWERED” will be received by the local side that the connection is accepted.
After the connection is accepted, Milltooth on both sender's and receiver's phones will create four threads.
1.	Record thread.
It will capture the audio from the telephone microphone saving it in an array of bytes.

2. Send thread.
Will wait for a fixed time depends on the amount of recorded data, when reaches the burst size, data will be sent.
3. Receive thread.
Receiving from the remote device and save data in receiving array of bytes buffer.
4. Play thread.
Will wait for a fixed time depends on the amount of received data, when reaches the burst size, data will be played.

Knowing that threads 1 & 2 are synchronized even as 3 & 4 too.

When one of devices ends the call, the program will close recorder and player threads and stops the audio sending, receiving buffers backing to the device select list on the two sides (remote & local).

Hint: local side is your phone, and the remote side is your friend’s one.

Figure 4.1 in the next page describes call over Bluetooth technology using Milltooth application in details.
 

When starting Milltooth application it asks the user to activate Bluetooth connection.
If permission granted then it starts initializing Bluetooth server and searching for devices.









After searching, Milltooth lists all the devices that it caught in its range and asks the user to select one of them to call it.
When the user selects a remote device and press call, the local device will send a request message asking the remote device to enter a session with it.













The requested phone will receive the message shown in fig 4.1 c and the user is allowed to accept the connection and start the call session or to reject the connection and cancel the connection.
	

















If the connection is rejected a message is sent back to caller main page to allow him/her to select another device to call.
If connection is accepted, call over Bluetooth is start and threads to record / send / receive / play audio are initiated.
Any of the two users can end the call by pressing “End Call”, an Ending message “ENDCALL” will be sent and when received the call is terminated.
 
When the connection is terminated both sender and receiver will see the same message shown in "fig 4.1 e" which gives some information about me "Hudhaifa Shatnawi" as the author of the application.


 

 

	Conclusion

Milltooth is an application that I developed as a graduation project for completing the bachelor degree requirements at the faculty of Prince Hussein Ben Abdullah of information technology at Al AlBayt University.

Milltooth is designed to work over mobiles which have Bluetooth facility. The application is designed to allow two mobile devices users to talk with each other over Bluetooth waves in.
The idea is new, and I expect that it will be widely accepted by mobile phone users since it saves a lot of money by allowing workers in the same company for example to talk with each other over Bluetooth without the help of the operator of the mobile network.
The application is designed and developed but still faces some problems related to real time transfer of voice and it needs a little more time to get over it.

	Recommendation

I recommend to support and adopt this application and promote it and market it and to give me any help or ideas that can help me to overcome the problems that I face in my application.
 

 

Appendix 1: Abstract in Arabic

الملخص باللغـة العربيـة

ميلتوث "Milltooth" عبارة عن تطبيق حاسوبي للأجهزة الخلوية قمت بتطويره كمشروع تخرج استكمالا لمتطلبات درجة البكالوريوس في كلية الأمير الحسين بن عبدالله لتكنولوجيا المعلومات في جامعة آل البيت.
التطبيق يهدف للسماح لمستخدمي أجهزة الهاتف الخلوية التي تحتوي خاصية البلوتوث بالتحدث بالصوت عبر موجات البلوتوث دون الحاجة لخدمات مشغل الشبكة ودون دفع رسوم إضافية أو الحاجة لمعدات خاصة إضافية.
إن فكرة التطبيق جديدة حيث لم يسبق لشركات الهاتف أن عملت هذا النظام, كما أنني بحثت في الانترنت ولم أجد أي نتائج عن هذا الموضوع. لذلك فإنني أتوقع أن ينتشر البرنامج بين مستخدمي الهواتف الخلوية التي تحتوي البلوتوث.
 

Appendix 2: JAVA code

The following is a JAVA code sample that I programmed in developing Milltooth
Audio Processing:

Capture Audio:
    /* 
     * Initialize Player object and set attributes 
     * @param: capture take audio, video or image
     * @param: encoding take amr, wav, etc...
     * 
     * Then create RecordControl object and ByteArrayOutputStream object.
     * put ByteArrayOutputStream object in RecordControl to record in it
     * and start record.
     */
    Player player = Manager.createPlayer( “capture://audio?encoding=amr” );
    player.realize();
    RecordControl recordControl = ( RecordControl ) player.getControl( 
RecordControl” );
    ByteArrayOutputStream output = new ByteArrayOutputStream();
    recordControl.setRecordStream( output );
    recordControl.startRecord();
    player.start();

Play Audio:
    /* 
     * create a buffer to store recorded bytes
     * InputStream object uses to put recorded voice into buffer
     */
    byte[] buffer = store.getRecord( recordNumber );
    InputStream is = new ByteArrayInputStream( buffer );
    Player player = Manager.createPlayer( is, "audio/x-wav” );
    player.prefetch();
    player.start();

End Capture:
    /* 
     * stop player and RecordControl then commit.
     */
    player.stop();
    recordControl.stopRecord();
    recordControl.commit();











Bluetooth:

Device Inquiry:
    /* 
     * @(#) MyClass.java
     * implements DiscoveryListener interface and override its own method 
     * 
     * inquire: is a user define method that setup a local device
     * 
     * deviceDiscovered: Called when a device is found during an inquiry.
     *      An inquiry searches for devices that are discoverable. The same 
     *      device may be returned multiple times.
     *      @param: dev - the device that was found during the inquiry
     *      @param: cod - the service classes, major device class, and minor 
     *           device class of the remote device.
     * 
     * inquiryCompleted: Called when an inquiry is completed. The discType 
     *      will be INQUIRY_COMPLETED if the inquiry ended normally or 
     *      INQUIRY_TERMINATED if the inquiry was canceled by a call to 
     *      DiscoveryAgent.cancelInquiry(). The discType will be 
     *      INQUIRY_ERROR if an error occurred while processing the inquiry 
     *      causing the inquiry to end abnormally.
     *      @param: discType - the type of request that was completed; either 
     *           INQUIRY_COMPLETED, INQUIRY_TERMINATED, or INQUIRY_ERROR
     */
    class MyClass 
            implements DiscoveryListener {
        public void inquire() {
            try {
                LocalDevice local = LocalDevice.getLocalDevice();
                local.setDiscoverable( DiscoveryAgent.DISCOVERABLE );
                DiscoveryAgent agent = local.getDiscoveryAgent();
                synchronized ( this ) {
                    done = false;
                    agent.startInquiry( DiscoveryAgent.GIAC, this );
                    while ( !done ) wait();
                } // END: 
            } catch ( BluetoothStateException ex ) {}
        } // END: inquire
        public void deviceDiscovered( RemoteDevice dev, DeviceClass cod ) {
            if ( ( cod.getMajorDeviceClass() == 0x200 ) &&  // phone
             ( cod.getMinorDeviceClass() == 0x04 ) )        // cellular
                remoteDevices.addElement( dev );
        } // END: deviceDiscovered
        public void inquiryCompleted( int discType ) {
            done = true;
            synchronized ( this ) { notifyAll(); }
        } // END: inquiryCompleted
        private Vector remoteDevices = new Vector();
        private boolean done = false;
    } // END: class MyClass




Registering a Service:
    /* 
     * Create LocalDevice object that describe local device.
     * GIAC mean make this device general or allow all devices to discover it 
     * Bluetooth URL with BTSSP contain:
     *      btspp as protocol name
     *      Bluetooth address or localhost for server
     *      UUID
     *      name is a name of service you are registered  
     *      and you can add other optional parts like...
     */
    String serviceUuidStr = "81D4852164FE4FF0A47F193BF803FABC";
    StreamConnection conn = null;
    StreamConnectionNotifier notifier = null;
    try {
        LocalDevice local = LocalDevice.getLocalDevice();
        local.setDiscoverable( DiscoveryAgent.GIAC );
        String url = "btspp://localhost:" + serviceUuidStr + 
            ";name=Milltooth";
        notifier = ( StreamConnectionNotifier ) Connector.open( url );
        conn = ( StreamConnection ) notifier.acceptAndOpen();
    } catch ( BluetoothStateException ex ) {
    } catch ( IOException ex ) {}

Opening a Connection:
    /* 
     * handleConnection method is take service record, and create 
     * StreamConnection object that use 
     * to open Serial Port connection, and InputStream object use for send 
     * data, and OutputStream receive data
     * 
     * @param: rec - describes characteristics of a Bluetooth service, and 
     *      contains a set of service attributes, where each service 
     *      attribute is an (ID, value) pair. A Bluetooth attribute ID is a 
     *      16-bit unsigned integer, and an attribute value is a DataElement
     */
    void handleConnection( ServiceRecord rec ) {
        StreamConnection conn = null;
        InputStream in = null;
        OutputStream out = null;
        String url = rec.getConnectionURL(
            ServiceRecord.NOAUTHENTICATE_NOENCRYPT, true );  // be master
            // url-> btspp://00E003364338:81D4852164FE4FF0A47F193BF803FABC
        try {
            conn = ( StreamConnection ) Connector.open( url );
            in = conn.openInputStream();
            out = conn.openOutputStream();
            // do something useful with the streams
            in.close();
            out.close();
            conn.close();
        } catch ( IOException ex ) {}
    } // END: handleConnection


MultiThreading:

Set method:
    /* 
     * Set method is take sub buffer from Recorder or Receiver and put it in 
     * the super buffer
     * @param: value is sub buffer to put in super buffer given from Recorder 
     * or Receiver
     * If buffer is full the set method well wait while get method take bytes
     */
    public synchronized void set( byte[] value ) {
        ready = value.length;
        while ( ( recorded + ready ) >= ( sent ) && loop ) {
            wait(); 
        } // END: while
        int i, j;
        for ( i = recorded, j = 0; j < value.length; i++, j++ ) {
            if ( i == buffer.length ) {
                i = 0;
                loop = !loop;
            } // END: if
            buffer[ i ] = value[ j ];
        } // END: for
        recorded = i;
        notify();
    } // END: set

Get method:
    /* 
     * Get method is take data from super buffer and put in sub buffers 
     * @return: toReturn is sub buffer from super buffer given to Sender
     * or Player
     * If buffer is empty get method well wait while set method given bytes
     */
    public synchronized byte[] get(){
        while ( ( sent + ready ) >= recorded && !loop )  {
            wait();
        } // END: while
        byte[] toReturn = new byte[ ready ];
        int i, j;
        for ( i = sent, j = 0; j < ready; i++, j++ ) {
            if ( i == buffer.length ) {
                i = 0;
                loop = !loop;
            } // END: if
            toReturn[ j ] = buffer[ i ];
        } // END: for
        notify();
        sent = i;
        return toReturn;
    } // END: get
Put to buffer:
    /* 
     * @(#) PutThread.java
     * clarify how can record and store bytes in same time
     * PutThread and GetThread are doing in the same buffer
     */
    public class PutThread
            extends Thread {    
        public void run() {
            while ( !done ) {
                try {
                    final Random r = new Random();
                    Thread.sleep( 50 + r.nextInt() % 100 );
                    timer.schedule(
                        new TimerTask() {
                public void run() {
                    int temp = ( count + ( int ) r.nextInt() % 100 );
                    temp = ( temp >= recorded.length() - 1 ? 
                        ( recorded.length() - 2 ) : temp );
                    toSend = "" + recorded.substring( count, temp );
                    count = temp;
                    sharedLocation.set( toSend.toCharArray() );
                } // END: run
                    }, 300 );
                } catch ( InterruptedException exception ) {}
            } // END: while
        } // END: run
        private Buffer sharedLocation;
    } // END: class PutThread

Get from buffer:
    /* 
     * @(#) GetThread.java
     * clarify how can read and send bytes in same time
     * GetThread and PutThread are doing in the same buffer
     */
    public class GetThread
            extends Thread {    
        public void run() {
            int count = 0;
            while ( !done ) {
                try {
                    Random r = new Random();
                    Thread.sleep( 50 + r.nextInt() % 100 );                
                    byte[] temp = sharedToReadLocation.get();
                    count += temp.length;
                    btnet.sendVoice( new String( temp ) );
                } catch ( InterruptedException exception ) {}
            } // END: while
        } // END: run   
        private Buffer sharedLocation;    
    } // END: class GetThread

