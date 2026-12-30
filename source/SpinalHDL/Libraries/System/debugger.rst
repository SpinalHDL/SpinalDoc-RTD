.. role:: raw-html-m2r(raw)
   :format: html

.. _systemdebugger:

System
======

JtagBridge
----------

JtagBridge and its related modules translate from a JTAG TAP to the SystemDebuggerRemoteBus interface. They're configured by SystemDebuggerConfig:

.. list-table::
   :header-rows: 1
   :widths: 1 1 1

   * - Parameter name
     - Type
     - Default
   * - memAddressWidth
     - Int
     - 32
   * - memDataWidth
     - Int
     - 32
   * - remoteCmdWidth
     - Int
     - 1

Interfaces
^^^^^^^^^^

SystemDebuggerRemoteBus:

.. list-table::
   :header-rows: 1
   :widths: 1 1 1 10

   * - Signal
     - Type
     - Driver
     - Description
   * - cmd
     - Stream(Fragment(Bits(remoteCmdWidth bits)))
     - Master
     - (Generally) 1 bit stream of bits from the JTAG data register
   * - rsp
     - Stream(SystemDebuggerRsp)
     - Slave
     - SystemDebuggerRsp stream from the slave (shown below)

SystemDebuggerRsp:

.. list-table::
   :header-rows: 1
   :widths: 1 1 10

   * - Signal
     - Type
     - Description
   * - error
     - Bool()
     - Indicates to the JTAG master device that an error occured in servicing its request
   * - data
     - Bits(memDataWidth bits)
     - Data returned from the downstream device on a successful operation

JtagBridge
^^^^^^^^^^

There are 3 variants of JtagBridge, each translates a different interface to the SystemDebuggerRemoteBus interface described above:

.. list-table::
   :header-rows: 1
   :widths: 1 1 10

   * - Name
     - JTAG Interface
     - Description
   * - JtagBridge
     - Jtag()
     - Translates a physical JTAG interface (TDI, TDO, TMS, TCK) to SystemDebuggerRemoteBus

       Instructions: 1 - IDCODE, 2 - WRITE, 3 - READ
   * - JtagBridgeNoTap
     - JtagTapInstructionCtrl()
     - Translates the JtagTapInstructionCtrl from ``BSCANE2.toJtagTapInstructionCtrl`` or ``VJTAG.toJtagTapInstructionCtrl`` to SystemDebuggerRemoteBus

       Instructions: 0 - WRITE, 1 - READ
   * - VJtagBridge
     - None
     - Translates the Altera virtual Jtag from sld_virtual_jtag to SystemDebuggerRemoteBus

       Instructions: 0 - WRITE, 1 - READ

SystemDebugger
--------------

SystemDebugger translates the ``SystemDebuggerRemoteBus`` interface to the ``SystemDebuggerMemBus`` interface, which can then be translated into several more standard memory interfaces.

SystemDebuggerMemBus contains two interfaces

.. list-table::
   :header-rows: 1
   :widths: 1 1 1 10

   * - Name
     - Type
     - Driver
     - Description
   * - cmd
     - Stream(SystemDebuggerMemCmd())
     - Master
     - Contains the memory command to execute on the bus, described below
   * - rsp
     - Flow(Bits(memDataWidth bits))
     - Slave
     - Contains the data read from a memory read operation, with a valid signal

SystemDebuggerMemCmd
^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 1 1 10

   * - Name
     - Type
     - Description
   * - address
     - UInt(memAddressWidth bits)
     - Address of the memory operation
   * - data
     - Bits(memDataWidth bits)
     - For writes, the data to write to the memory bus. For reads this appears to be ignored
   * - wr
     - Bool
     - True/False - perform a write / perform a read
   * - size
     - UInt(log2Up(log2Up(memDataWidth/8)+1) bits)
     - The log base 2 of the desired write size. 0 -> 8 bits, 1 -> 16 bits, 2 -> 32 bits, etc.

SystemDebugger translates the data from the SystemDebuggerRemoteBus to SystemDebuggerMemBus with:

    - For the command path (i.e. JTAG -> Remote Bus -> System Debugger), it uses a ``StreamFragmentBitsDispatcher`` to shift the incoming bits from the JTAG Data Register into the ``SystemDebuggerMemCmd`` bundle. However the ``StreamFragmentBitsDispatcher`` also requires this data to be prefixed with an 8 bit header of 0x00.

    - For the response path (i.e. System Debugger -> Remote Bus -> JTAG), it sets the response bundle's valid and data signals to the memory bus's valid and payload signals.


Usage
-----

To actually use the SystemDebugger from a JTAG interface, you'll need to do the following


Memory Write
^^^^^^^^^^^^

1. Set the JTAG interface's instruction register to the WRITE instruction (0 for VJtagBridge and JtagBridgeNoTap, 2 for JtagBridge)
2. Shift the following fields to the data register, lsb first:

.. list-table::
   :header-rows: 1
   :widths: 1 1 10

   * - Name
     - width
     - Description
   * - Header
     - 8 bits
     - always 0
   * - Address
     - memAddressWidth bits (default 32)
     - memory address
   * - Data
     - memDataWidth bits (default 32)
     - data to write
   * - Write
     - 1 bits
     - 1/True to write
   * - Size
     - log2Up(log2Up(memDataWidth/8)+1) bits (default 2) 
     - 0 for an 8 bit write, 1 for 16 bit write, 2 for 32 bit write, etc.

3. Shift the JTAG state machine through DR_EXIT and DR_UPDATE back to IDLE
       
   
Memory Read
^^^^^^^^^^^^

1. Set the JTAG interface's instruction register to the WRITE instruction (0 for VJtagBridge and JtagBridgeNoTap, 2 for JtagBridge)
2. Shift the following fields to the data register, lsb first:

.. list-table::
   :header-rows: 1
   :widths: 1 1 10

   * - Name
     - width
     - Description
   * - Header
     - 8 bits
     - always 0
   * - Address
     - memAddressWidth bits (default 32)
     - memory address
   * - Data
     - memDataWidth bits (default 32)
     - ignored by a read command, set to 0
   * - Write
     - 1 bits
     - 0/False to read
   * - Size
     - log2Up(log2Up(memDataWidth/8)+1) bits (default 2) 
     - 0 for an 8 bit read, 1 for 16 bit read, 2 for 32 bit read, etc.

3. Shift the JTAG state machine through DR_EXIT and DR_UPDATE back to IDLE
       
4. Set the JTAG interface's instruction register to the READ instruction (1 for VJtagBridge and JtagBridgeNoTap, 3 for JtagBridge)
5. Shift ``(memDataWidth + 2)`` 0 bits into the data register
6. Shift the JTAG state machine through DR_EXIT and DR_UPDATE back to IDLE
7. Interpret the data returned from the data register as:
   
.. list-table::
   :header-rows: 1
   :widths: 1 1 10

   * - Bits
     - Name
     - Description
   * - 0
     - Valid
     - 1/True when a response has been received from the previous read command
   * - 1
     - Error
     - 1/True when an error has occurred on the previous command (SystemDebugger hardcodes it as False)
   * - 2 to memDataWidth+1
     - Data
     - Data read from the previous read command, lsb to msb
