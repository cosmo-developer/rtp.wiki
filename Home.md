Welcome to the RTP wiki!
### Here RTP sort for Remote Transport Protocol for Transporting java serialized object over the internet.

***
RTP provides annotations and interfaces to make a server that contains services and a client that request which service to be executed and return result from the server.
### Example of a server-side program
```java package org.cosmo.remotetransport.example;

import org.cosmo.remotetransport.exceptions.InvalidRemoteException;
import org.cosmo.remotetransport.registry.ServerRegistryManager;
import org.cosmo.remotetransport.registry.RegistryManagerFactory;
public class Main {
    /**
     *
     * @param args
     * @throws InvalidRemoteException
     */
    public static void main(String[] args) throws InvalidRemoteException {
        ServerRegistryManager rm= RegistryManagerFactory.getServerRegistryManager();
        rm.port(8058);
        rm.register(ExampleRemote.class);
        rm.register(FileService.class);
        rm.run();
    }
}
```

### Some services example
**ExampleRemote.java**
```java package org.cosmo.remotetransport.example;

import org.cosmo.remotetransport.annotations.RemoteControlled;
import org.cosmo.remotetransport.annotations.RemoteMethod;
import org.cosmo.remotetransport.annotations.RemoteParam;

import java.net.InetAddress;
import java.net.UnknownHostException;

/**
 * @author Sonu Aryan
 */
@RemoteControlled(name = "example")
public class ExampleRemote {
    /**
     *
     * @param message
     * @return
     * @throws UnknownHostException
     */
    @RemoteMethod(name = "print")
    public InetAddress show(@RemoteParam(name = "msg")String message) throws UnknownHostException {
        System.out.println(message);
        return InetAddress.getLocalHost();//return in response
    }
}

```
***FileService.java***
```java
package org.cosmo.remotetransport.example;

import org.cosmo.remotetransport.annotations.RemoteControlled;
import org.cosmo.remotetransport.annotations.RemoteMethod;
import org.cosmo.remotetransport.annotations.RemoteParam;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;

@RemoteControlled(name="fileservice")
public class FileService {
    @RemoteMethod(name = "createFile")
    public Object createMyFile(@RemoteParam(name = "filename")String name){
        try {
            return new File(name).createNewFile();
        }catch (IOException e){
            return e;
        }
    }
    @RemoteMethod(name="deleteFile")
    public boolean deleteMyFile(@RemoteParam(name="filename")String name){
        return new File(name).delete();
    }
    @RemoteMethod(name = "writeFile")
    public Object writeInMyFile(
            @RemoteParam(name = "filename")String name,
            @RemoteParam(name = "data")byte[] data) {
        try (FileOutputStream fos = new FileOutputStream(name)) {
            fos.write(data);
            fos.flush();
        } catch (FileNotFoundException e) {
            return e;
        } catch (IOException exception) {
            return exception;
        }
        return true;
    }

}
```
### Example of client-side program
```java
package org.cosmo.remotetransport.example;
/**
 * @author Sonu Aryan
 */

import org.cosmo.remotetransport.exceptions.InvalidProtocolException;
import org.cosmo.remotetransport.inbuilt.InbuiltServices;
import org.cosmo.remotetransport.session.RTPSession;


public class RTPSessionExample {
    public static void main(String[] args) throws InvalidProtocolException {
        String host="localhost";//connect on local network
        int port=8058;
        RTPSession rtpSession=RTPSession.getInstance();
        rtpSession.addService(host,port, InbuiltServices.DEVICE_INFO_PROVIDER_SERVICES,"osname");
        rtpSession.addService(host,port,"fileservice","writeFile","filename","data");
        int deleteFile=rtpSession.addServiceEx(host,port,"fileservice","deleteFile","filename");
        System.out.println(rtpSession.getServiceParams(0));
        System.out.println(rtpSession.query(0));
        System.out.println(rtpSession.query(1,"Hello.txt","Hello World".getBytes()));
        System.out.println(rtpSession.query(deleteFile,"Hello.txt"));
        rtpSession.addService(
                host,
                port,
                InbuiltServices.SERVICE_INFO_PROVIDER_SERVICES,
                "name",
                "si"
        );
        rtpSession.addService(
                host,
                port,
                InbuiltServices.SERVICE_INFO_PROVIDER_SERVICES,
                "nos"
        );
        System.out.println(rtpSession.query(3,3));
        System.out.println("Number of services:"+rtpSession.query(4));
        rtpSession.addService(
                host,
                port,
                InbuiltServices.SERVICE_INFO_PROVIDER_SERVICES,
                "mos",
                "name",
                "mi"
        );
        System.out.println(rtpSession.query(5,rtpSession.query(3,1),2));
        int ipAddress=rtpSession.addServiceEx(
                host,
                port,
                "example",
                "print",
                "msg"
                );
        System.out.println(rtpSession.query(ipAddress,"Hello World"));
    }
}

```