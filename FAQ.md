### How can we know that native library is getting loaded at run-time.
If the library is not loaded following error will be encountered;

java.lang.NullPointerException
	at com.embeddedunveiled.serial.SerialComJNINativeInterface.loadNativeLibrary(SerialComJNINativeInterface.java:138)
	at com.embeddedunveiled.serial.SerialComJNINativeInterface.<clinit>(SerialComJNINativeInterface.java:37)
	at com.embeddedunveiled.serial.SerialComManager.<init>(SerialComManager.java:188)
	at example.Test1.main(Test1.java:16)
Exception in thread "main" java.lang.UnsatisfiedLinkError: com.embeddedunveiled.serial.SerialComJNINativeInterface.initNativeLib()I
	at com.embeddedunveiled.serial.SerialComJNINativeInterface.initNativeLib(Native Method)
	at com.embeddedunveiled.serial.SerialComJNINativeInterface.<init>(SerialComJNINativeInterface.java:45)
	at com.embeddedunveiled.serial.SerialComManager.<init>(SerialComManager.java:188)
	at example.Test1.main(Test1.java:16)