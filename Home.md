# ****Welcome to the Python_SI114x and si1145 wiki!

## ## Python library for accessing the SI1145 temperature sensor on a Raspberry Pi.
## ## The si114x is a rewrite of the original code by THP-Joe. The si114x module makes a base class SI114X which works identically with the original SI1145 module. The si1145 module creates the 1145 class which inherits from the 114x and adds multiple functions including reading/setting gain, integration time, and other gain affecting parameters. It allow channel selection, and control and reading of interrupt registers, setting measuring rate, manual reads, changing I2C address, background noise calibration, gain correction and lux calculation. It includes extensive Docstring help available with help(xxx) in interactive mode.  Designed specifically to work with the Adafruit SI1145 sensors ----> https://www.adafruit.com/product/1777


***

Help on module si114x:

NAME
    si114x

DESCRIPTION
  This is a modification of the THP-JOE/Python_SI1145 code to make it more appropriate as a base class for all the 1145-7 sensors.  

It requires the  [Adafruit_Python_GPIO library](https://github.com/adafruit/Adafruit_Python_GPIO.git) 

The original code was written by by Joe Gutting. It was modified by khill Nx7H and documentation added.
  
Credit to Adafruit for their Arduino SI1145 library as well as their Adafruit GPIO I2C library. Also to Tony Dicola for his BMP python library which used as a template by Joe. 

The examples directory shows example of usage

CLASSES
    builtins.object
        SI114X
    
    class SI114X(builtins.object)
     |  # Class creates SI114X instance
     |  
     |  Methods defined here:
     |  
     |  __init__(self, address=96, busnum=1)
     |      (default [I2C address of SI1145=0x60], [I2C bus number])
     |      intitalizes to default mode (UV,Vis,IR and Prox 1)
     |      enables all interupts and starts in autonomous mode
     |  
     |  readIR(self)
     |      #returns IR light levels
     |  
     |  readParam(self, p)
     |      (parameter) returns value of parameter, no decoding
     |  
     |  readProx(self)
     |      # Returns "Proximity" - assumes an IR LED is attached to LED
     |  
     |  readUV(self)
     |      # returns the UV index * 100 (divide by 100 to get the index)
     |  
     |  readVisible(self)
     |      #returns visible + IR light levels
     |  
     |  writeParam(self, p, v)
     |      writes value to the parameter memory and verifies value is written
     |      
     |      (parameter, value)
     |  
     |  ----------------------------------------------------------------------

   Contains register address, commands and default flags
   FILE
    /home/pi/Python_SI1145/SI1145/si114x.py


***


Help on module si1145:

NAME
    si1145 - # by Khill NX7H

DESCRIPTION
     Expands the base code and adds code to set/read the gain, integration time, measuring intervals, set up interrupts and interrogate status registers.  It includes code calibrate noise level and to calculate lux which is in fair agreement with the TSL2591 calculations.  It uses SI114X class as a base class.  Examples of use are included in the self test code.  see the [Silicon Labs SI1145/46/47 data sheet](https://www.silabs.com/Support%20Documents/TechnicalDocs/Si1145-46-47.pdf) for description of registers and programming hints.

Usable channel names: 'Vis', 'IR', 'PS1', 'Aux', 'UV'

CLASSES
    si114x.SI114X(builtins.object)
        SI1145
    
    class SI1145(si114x.SI114X)': 
     |  Method resolution order:
     |      SI1145
     |      si114x.SI114X
     |      builtins.object
     |  
     |  Methods defined here:
     |  
     |  calc_gaincorr(self)
     |      Calculate gain correction factor based on the gain, range
     |      and align settings.
     |      
     |      Returns  a dictionary { channel: correctionfactor }
     |  
     |  chan_sel_encode(self, *pargs)
     |      encode channels for CHLIST
     |  
     |  decodeCHLIST(self)
     |      decodeCHLIST()
     |      returns a list of the channels currently enabled
     |  
     |  enableInt(self, int_cfg=1, int_en_ALS=1, int_en_PS1=4)
     |      enables interrupts.  Default: all interrupts.
     |      
     |      (enable interupt pin, enable individual channels)
     |      both must be set to enable interupt pin to go live
     |      
     |      Returns tuple (Infconfig, int_enable)
     |  
     |  readChan_enable(self)
     |      # read Chlist channels enabled not decoded
     |  
     |  readDarkCnt(self)
     |      calibrates the dark count
     |      
     |      sets global variables
     |      returns (visible dark cnt, ir dark cnt)
     |  
     |  readGain(self, chan)
     |      read gain parameters
     |      
     |      returns a tuple (gain, rng, rec_period, align)
     |      the PS1 align is not decoded
     |  
     |  readInt_en(self)
     |      # returns contents of IntCFG and IRQENable register as a tuple
     |  
     |  readInt_stat(self)
     |      # return Interrupt status register
     |  
     |  readLux(self, coef=(5.41, -0.08), readdark=False)
     |      Returns Lux Calculation
     |      
     |      ( (visible_coefficient, IR_coefficient), read dark count )
     |      
     |      Uses first 2 entries from lux_coef dictionary.
     |      default is reference with no cover.
     |      Corrected for dark count, gain settings.  Does not check for
     |      overflow.  Set readdark to true to calculate an average dark count.
     |  
     |  readMeasRate(self)
     |      # read Measuring rate. Value * 31.25 uS = measuremnt interval
     |  
     |  readReg(self, reg)
     |      # Returns 8 bit unsigned value of the requested register
     |  
     |  readResponse(self)
     |      Returns value in response register.
     |      
     |      This register is set in response to a write to the command
     |      register or an overflow error in measurements.  If bit 7 is set
     |      Error status is written in the lower nibble.  If it is not
     |      set, the lower nibble contains a count of the successfule commands.
     |      It is cleared by writting a NOOP or Reset command to Command register.
     |  
     |  readSensor(self, chan)
     |      returns the sensor assignment for configurable channels
     |      
     |      Sensor settings:  0x00 Small IR photodiode
     |                        0x02 Visible photodiode
     |                        0x03 Large IR photodiode
     |                        0x06 no photodiode (reference for ambient IR
     |                        or visble light)
     |                        0x25 Gnd voltage (reference for voltage and temp)
     |                        0x65 temperature need to subtract gnd voltage
     |                        0x75 Vdd voltage need to subtract gnd voltage
     |      
     |      returns (channel, sensor selected, bool(enabled status))
     |  
     |  restart(self, *chans, meas_rate=255, auto=True, int_enable=True)
     |      restart ([ channel list, measuring rate, autonomous mode, enable interupts])
     |      defaults to all channels except aux, autonomous and enables interrupts
     |      
     |      Gain is set to normal signal and default gain.  Default sensor selection
     |  
     |  selectSensor(self, chan, sensor)
     |      Selects the sensor for the configurable channels.
     |      No error checking done.  Channel must be enabled seperately.
     |      
     |      (channel, sensor)
     |      
     |      Allowable channels: PS1 -- small and large IR                                         
     |                          Raw -- all sensors
     |                          Aux -- temp and Vdd
     |                          IR  -- small and large IR
     |                          Raw and PS1 are mutually exclusive
     |      
     |      Sensor settings:  0x00 Small IR photodiode
     |                        0x02 Visible photodiode
     |                        0x03 Large IR photodiode
     |                        0x06 no photodiode (reference for ambient IR or visble light)
     |                        0x25 Gnd voltage (reference for voltage and temp)
     |                        0x65 temperature need to subtract gnd voltage
     |                        0x75 Vdd voltage need to subtract gnd voltage
     |      
     |      returns (channel, sensor setting)
     |  
     |  setup_led(self, led_current=3, sensor=3)
     |      sets up LED current and select which sensor to use for proximty
     |      measurements.  The 1145 only has 1 LED available.
     |      
     |      Defaults to ca. 22 mA.   0 = 0 mA to 0x0f = ca. 359 mA,
     |      !!!!!Use with caution!!!!!!!
     |      
     |      TODO generalize for 1146 and 47
     |  
     |  writeChan_enable(self, *pargs)
     |      Enables the desired channels for use.
     |      
     |      Expects char values for desired channels.
     |      Valid args are 'Vis', 'UV', 'IR', 'Aux' and 'PS1'.
     |      Set all values at the same time.
     |        
     |      Sets default to UV, IR, Vis and PS1 if no parameters sent
     |      
     |      Returns the value writen to the register
     |  
     |  writeCommand(self, command)
     |      Writes command to command register.
     |      
     |      (command)
     |       
     |      User should check and clear response register  before
     |      sending a series of commands. 
     |      
     |      returns the value in the Response register.
     |  
     |  writeGain(self, chan, gain=0, rng=0, rec_period=-1, align=0)
     |      sets gain (integration time), recovery time, sensitivity
     |      range and encoding alignment for selected channel
     |      
     |      (channel, gain, range, recovery time, alignment)
     |      
     |      defaults: gain 1x, range Normal Signal, Rec_period 511 clocks, align MSB
     |      recovery period is automatically set to 2 ** 1's complement of
     |      gain if not set explicitly. If range set for High signal rec is set
     |      to 1 clock
     |      returns (gain, range, recovery period, align)
     |  
     |  writeMeasRate(self, rate=255)
     |      set time for next measurement
     |      
     |      (rate)  sets measuring rate.
     |      Value is multilplied by 31.25 uS
     |      default to 0xff * 31.25 uS = 7.968 mS
     |  
     |  writeReg(self, reg, val)
     |      writes 8 bit value to register
     |      
     |      (register, unsigned value)
     |      Verifies write and returns value writen to register
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  channelD = {'IR': 30, 'PS1': 11, 'Vis': 17}
     |  
     |  irdark = 253
     |  
     |  lux_coef = {'Ref': ..... }
     |  
     |  visdark = 260
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from si114x.SI114X:
     |  
     |  __init__(self, address=96, busnum=1)
     |      (default [I2C address of SI1145=0x60], [I2C bus number])
     |      intitalizes to default mode (UV,Vis,IR and Prox 1)
     |      enables all interupts and starts in autonomous mode
     |  
     |  readIR(self)
     |      #returns IR light levels
     |  
     |  readParam(self, p)
     |      (parameter) returns value of parameter, no decoding
     |  
     |  readProx(self)
     |      # Returns "Proximity" - assumes an IR LED is attached to LED
     |  
     |  readUV(self)
     |      # returns the UV index * 100 (divide by 100 to get the index)
     |  
     |  readVisible(self)
     |      #returns visible + IR light levels
     |  
     |  writeParam(self, p, v)
     |      writes value to the parameter memory and verifies value is written
     |      
     |      (parameter, value)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from si114x.SI114X:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FILE
    /home/pi/Python_SI1145/SI1145/si1145.py



