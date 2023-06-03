## Public API
The BBRTC class exposes the methods detailed below.<br>

This is the entire class definition for BBRTC:<br>

```C
class BBRTC {
    BBRTC() {}
    ~BBRTC() {};
    int getType();
    int getStatus();
    int init(int iSDA=-1, int iSCL=-1, bool bWire = true);
    void setFreq(int iFreq);
    void setAlarm(uint8_t type, struct tm *thetime);
    int getTemp();
    void setTime(struct tm *pTime);
    void getTime(struct tm *pTime);
    void setCountdownAlarm(int iSeconds);
    void clearAlarms();
    uint32_t getEpoch();
    void setEpoch(uint32_t tt);

private:
    int _iRTCType;
    int _iRTCAddr;
    BBI2C _bb;
};
```
<br>
**init()**<br>
There are three optional parameters for the init method - the first two define the GPIO pins used for the I2C signals SDA & SCL and the third specifies whether to use hardware I2C (true) or bit bang I2C (false). For Arduino targets with default I2C pins, the init method can be called with no parameters. For MCUs with flexible I/O pins such as the ESP32 family, you can specify almost any GPIO pins to use. The init method will probe the I2C bus to see if the address of the supported devices responds and then initialize it. If a supported device is found and initialized successfully, init() will return RTC_SUCCESS otherwise RTC_FAILURE. The RTC type can then by queried with the getType() method.<br>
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
**setFreq(uint32_t iFreq)**<br>
For RTCs with a clock output pin, this method allows you to enable/disable the output and set its frequency. Only specific frequencies are available for each RTC. Here are the available frequencies for the 2 RTCs which support this feather:<br>
DS3231 - 8192Hz, 4096Hz, 1024Hz, 1Hz<br>
RV3032 - (low speed) 32768Hz, 1024Hz, 64Hz, 1Hz, (high speed) 8192Khz to 67.1Mhz in 8192Khz increments<br>
<br>
**setAlarm(uint8_t u8AlarmType, struct tm *time)**<br>
<br>
