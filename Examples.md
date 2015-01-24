# Examples
Below are some examples of how to use j232.

## Send A Text File
The following examples uses two hardware serial ports, connected by a null-modem cable and sends a text file from one to the other. It assumes serial ports `ttyS0` and `ttyS4` are available however these can be changed to suit in the classes `SerialPortTx` and `SerialPortRx`.  

#### SerialPortTest.java
```/*
 * Copyright (C) 2015 Kerry Billingham <contact@AvionicEngineers.com>.
 *
 * This library is free software; you can redistribute it and/or
 * modify it under the terms of the GNU Lesser General Public
 * License as published by the Free Software Foundation; either
 * version 2.1 of the License, or (at your option) any later version.
 *
 * This library is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
 * Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public
 * License along with this library; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301  USA
 */
package com.javatechnics.serialporttest;

import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * A simple test of j232 and libj232. Create two Runnable objects,
 * one a 'Transmit' Runnable (Tx) and the second a 'Receive' Runnable (Rx).
 * The Tx Runnable opens a local file (on permanent storage) and then sends is
 * via /dev/ttyS0. The Rx Runnable listens on /dev/ttyS4 for data and then
 * prints it as character datato the command line. Tx and Rx run in their own
 * threads and a physical link must exist between the two serial ports.
 * 
 * @author Kerry Billingham <contact@AvionicEngineers.com>
 */
public class SerialPortTest {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        SerialPortRx rx = new SerialPortRx();
        SerialPortTx tx = new SerialPortTx();
        Thread txThread = new Thread(tx);
        Thread rxThread = new Thread(rx);
        
        rxThread.start();
        txThread.start();
        try {
            txThread.join();
            Thread.sleep(3000);
            rx.endRx();
            rxThread.join();
        } catch (InterruptedException ex) {
            Logger.getLogger(SerialPortTest.class.getName()).log(Level.SEVERE, null, ex);
        }
        
    }
    
}
```


#### SerialPortTx.java
```
/*
 * Copyright (C) 2015 Kerry Billingham <contact@AvionicEngineers.com>.
 *
 * This library is free software; you can redistribute it and/or
 * modify it under the terms of the GNU Lesser General Public
 * License as published by the Free Software Foundation; either
 * version 2.1 of the License, or (at your option) any later version.
 *
 * This library is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
 * Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public
 * License along with this library; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301  USA
 */
package com.javatechnics.serialporttest;

import com.javatechnics.rs232.Serial;
import com.javatechnics.rs232.flags.ControlFlags;
import com.javatechnics.rs232.flags.InputFlags;
import com.javatechnics.rs232.flags.OpenFlags;
import com.javatechnics.rs232.flags.QueueSelector;
import com.javatechnics.rs232.flags.TerminalControlActions;
import com.javatechnics.rs232.struct.ControlCharacters;
import com.javatechnics.rs232.struct.TermIOS;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.util.EnumSet;
import java.util.HashMap;
import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * Transmit Runnable object.
 * Sets up ttyS0 to common settings as the receive serial port (which will be
 * ttyS4 - see SerialPortRx.java). Change 'deviceFile' field below to suit
 * your own set-up. Also change the path to the test file as appropriate.
 * 
 * @author Kerry Billingham <contact@AvionicEngineers.com>
 */
public class SerialPortTx implements Runnable{
    private Serial serial = new Serial();
    private final String deviceFile = "/dev/ttyS0";
    private TermIOS termios;

    public SerialPortTx() {
        /*
        Create a new termio structure.
        */
        termios = new TermIOS();
        /*
        Set-up the appropriate input flags (c_iflag)
        */
        termios.setInputFlags(EnumSet.of(InputFlags.IGNPAR));
        /*
        Set-up the appropriate control flags e.g. baud, local control
        */
        termios.setControlFlags(EnumSet.of(ControlFlags.B115200, 
                                            ControlFlags.CS8,
                                            ControlFlags.CLOCAL,
                                            ControlFlags.CRTSCTS));
        /*
        Create and apply a map of the desired control characters.
        */
        HashMap<ControlCharacters, Byte> hm = new HashMap<>();
        hm.put(ControlCharacters.VTIME, (byte) 0);
        hm.put(ControlCharacters.VMIN, (byte) 10);
        termios.setControlCharactersMap(hm);
    }
    
    
    
    @Override
    public void run() {
        try {
            /*
            Try to open the serial port.
            */
            serial.open(deviceFile, EnumSet.of(OpenFlags.O_WRONLY, OpenFlags.O_NOCTTY));
            /*
            Attempt to set the TermIOS structure i.e. terminal control attributes
            created earlier.
            */
            if (serial.setTerminalAttributes(TerminalControlActions.TCSANOW, termios) == 0){
                /*
                Flush the output buffer.
                */
                serial.flushQueue(QueueSelector.TCIOFLUSH);
                /*
                Open the local file which we are going to send.
                */
                FileInputStream fis = new FileInputStream(<change path as required>);
                OutputStream os = serial.getOutputStream();
                byte[] inputBytes = new byte[255];
                int available = 0, read = 0;
                while ((available = fis.available()) != 0){
                    /*
                    Read from the local file and write the bytes to the serial
                    port.
                    */
                    os.write(inputBytes, 0, fis.read(inputBytes, 0, Math.min(inputBytes.length,available)));
                }
                
            }
        } catch (IOException ex) {
            Logger.getLogger(SerialPortTx.class.getName()).log(Level.SEVERE, null, ex);
        } finally {
            try {
                serial.close();
            } catch (IOException ex) {
                Logger.getLogger(SerialPortTx.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
    }
    
}
```


#### SerialPortRx.java
```
/*
 * Copyright (C) 2015 Kerry Billingham <contact@AvionicEngineers.com>.
 *
 * This library is free software; you can redistribute it and/or
 * modify it under the terms of the GNU Lesser General Public
 * License as published by the Free Software Foundation; either
 * version 2.1 of the License, or (at your option) any later version.
 *
 * This library is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
 * Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public
 * License along with this library; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301  USA
 */
package com.javatechnics.serialporttest;

import com.javatechnics.rs232.Serial;
import com.javatechnics.rs232.flags.ControlFlags;
import com.javatechnics.rs232.flags.InputFlags;
import com.javatechnics.rs232.flags.OpenFlags;
import com.javatechnics.rs232.flags.QueueSelector;
import com.javatechnics.rs232.flags.TerminalControlActions;
import com.javatechnics.rs232.struct.ControlCharacters;
import com.javatechnics.rs232.struct.TermIOS;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.EnumSet;
import java.util.HashMap;
import java.util.logging.Level;
import java.util.logging.Logger;

/**
 * Receive Runnable object.
 * @author Kerry Billingham <contact@AvionicEngineers.com>
 */
public class SerialPortRx implements Runnable {
    private Serial serial = new Serial();
    private final String deviceFile = "/dev/ttyS4";
    private TermIOS termios;
    boolean loop = true;

    
    public SerialPortRx(){
        termios = new TermIOS();
        termios.setInputFlags(EnumSet.of(InputFlags.IGNPAR));
        termios.setControlFlags(EnumSet.of(ControlFlags.B115200, ControlFlags.CS8,
                                            ControlFlags.CLOCAL,
                                            ControlFlags.CREAD,
                                            ControlFlags.CRTSCTS));
        
        HashMap<ControlCharacters, Byte> hm = new HashMap<>();
        hm.put(ControlCharacters.VTIME, (byte) 0);
        hm.put(ControlCharacters.VMIN, (byte) 10);
        termios.setControlCharactersMap(hm);
    }
    
    @Override
    public void run() {
        try {
            serial.open(deviceFile, EnumSet.of(OpenFlags.O_RDONLY, OpenFlags.O_NOCTTY));
            if ((serial.setTerminalAttributes(TerminalControlActions.TCSANOW, termios) == 0)){
                serial.flushQueue(QueueSelector.TCIOFLUSH);
                BufferedReader in = new BufferedReader(new InputStreamReader(serial.getInputStream()));
                byte[] b = new byte[255];
                while (loop){
                    System.out.println(in.readLine());
                    System.out.flush();
                }
            }
        } catch (IOException ex) {
            Logger.getLogger(SerialPortRx.class.getName()).log(Level.SEVERE, null, ex);
        } finally {
            try {
                serial.close();
            } catch (IOException ex) {
                Logger.getLogger(SerialPortRx.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
    }
    
    public void endRx(){
        loop = false;
    }
    
}
```

One thing to note is that `SerialPortTest` will most likely appear to hang once the Tx Runnable has sent its data and Rx has displayed it. This is actually a design flaw in the example and is as a result of the terminal control settings set in the receiving serial port. In the receiving Runnable, the serial port is set to return when a _minimum_ of 10 characters are available. It is likely therefore that the receiving thread will block on the last read due to their not being enough characters to return.