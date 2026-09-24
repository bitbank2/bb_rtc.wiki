## Public API
The BBRTC class exposes the methods detailed below.<br>

This is the entire class definition for BBRTC:<br>

```C
class BBRTC {
    BBRTC() {}
    ~BBRTC() {};
    int getType();
    int getStatus();
    BBI2C *getBB();
    void setBB(BBI2C *pBB);
    int init(int iSDA=-1, int iSCL=-1, bool bWire = true, uint32_t u32Speed = 100000);
    void setFreq(int iFreq);
    void enableIRQ(bool bEnable);
    void setVBackup(bool bCharge);
    void setAlarm(uint8_t type, struct tm *thetime);
    int getTemp();
    void setTime(struct tm *pTime);
    void getTime(struct tm *pTime);
    void setCountdownAlarm(int iSeconds);
    void clearAlarms();
    uint32_t getEpoch();
    void setEpoch(uint32_t tt);
    void stop();

private:
    int _iRTCType;
    int _iRTCAddr;
    BBI2C _bb;
};
```

**init()**<br>
There are four optional parameters for the init method - the first two define the GPIO pins used for the I2C signals SDA & SCL, the third specifies whether to use hardware I2C (true) or bit bang I2C (false) and the fourth is the I2C clock frequency. For Arduino and esp-idf targets with default I2C pins, the init method can be called with no parameters - this indicates that the default I2C bus (Wire on Arduino, bus 0 on esp-idf) are already initialized. For MCUs with flexible I/O pins such as the ESP32 family, you can specify almost any GPIO pins to use. The init method will probe the I2C bus to see if the address of the supported devices responds and then initialize it. If a supported device is found and initialized successfully, init() will return RTC_SUCCESS otherwise RTC_ERROR. The RTC type can then by queried with the getType() method. On Linux, the first parameter is the i2c bus number defined in /dev/i2c*. You may need root privilege to access i2c depending on how your Linux user ID is set up.<br>
<br>
**getType()**<br>
Returns the enumerated RTC chip type detected (or RTC_UNKNOWN if it fails).<br>
<br>
**getStatus()**<br>
Returns the current power and IRQ status as a bit field with bits set for each option. The following bits are defined:<br>
#define STATUS_RUNNING 1<br>
#define STATUS_IRQ1_TRIGGERED 2<br>
#define STATUS_IRQ2_TRIGGERED 4<br>
<br>
**getTemp()**<br>
Returns the current temperature value (if this capability exists, otherwise 0) as an integer fraction (Celcius * 4). For example, the value 25.5C would be returned as 102.<br>
<br>
**setFreq(uint32_t iFreq)**<br>
For RTCs with a clock output pin, this method allows you to enable/disable the output and set its frequency. Only specific frequencies are available for each RTC. Here are the available frequencies for the 2 RTCs which support this feather:<br>
DS3231 - 8192Hz, 4096Hz, 1024Hz, 1Hz<br>
RV3032 - (low speed) 32768Hz, 1024Hz, 64Hz, 1Hz, (high speed) 8192Khz to 67.1Mhz in 8192Khz increments<br>
PCF8563/PCF85063A - 32768Hz, 1024Hz, 32Hz, 1Hz<br>
Passing a frequency of -1 disables the clock output.<br>
<br>
**enableIRQ(bool bEnable)**<br>
Enables or disables the interrupt (IRQ) pin feature available on every RTC. This pin is typically open-colector, active-low and activates when an alarm or timer has triggered. Normally you would want this feature enabled, so it is enabled by default.<br>
<br>
**setAlarm(uint8_t u8AlarmType, struct tm *time)**<br>
Sets an alarm (output on the INT pin as a low signal) for the given time. The alarm type can be one of:<br>
ALARM_SECOND = Once every second<br>
ALARM_MINUTE = Once every minute<br>
ALARM_HOUR = for a specific hour<br>
ALARM_TIME = When a specific hour:second match<br>
ALARM_DAY = When a specific day of the week and time match<br>
ALARM_DATE = When a specific day of the month and time match<br>
Not all alarm types are supported on all devices. For example, the DS3231 allows setting an alarm for a specific date+hh:mm:ss, but the RV3032 does not allow setting an alarm time down to the second.<br>
<br>
**setTime(struct tm *)**<br>
Sets the current time and date to the values passed in the tm structure pointer.<br>
<br>
**getTime(struct tm *)**<br>
Retrieves the current time and date and writes them into the passed tm structure pointer.<br>
<br>
**setCountdownAlarm(int iSeconds)**<br>
Sets an alarm based on an integer number of seconds from the current time. This feature is native to the RV3032, but doesn't exist on the DS3231 nor on the PCF8563, so on those devices, a fixed date/time offset alarm is set instead.<br>
<br>
**clearAlarms()**<br>
Clear all pending alarms and disable the interrupt (if set). This may be needed after an alarm is triggered in order to allow a new interrupt to occur<br>
<br>
**getEpoch()**<br>
Return the current time and date as a 32-bit value of seconds from Epoch (Jan 1, 1970). This feature is native to the RV3032, but simulated on the other supported RTC chips.<br>
<br>
**setEpoch(uint32_t tt)**<br>
Set the current time and date from a 32-bit epoch time (seconds since Jan 1, 1970). This feature is native to the RV3032, but simulated on the other supported RTC chips.<br>
<br>
**stop()**<br>
Stops the clock. This allows the RTC to use the minimum amount of power when stored or shipped (e.g. to not drain the backup battery).<br>
