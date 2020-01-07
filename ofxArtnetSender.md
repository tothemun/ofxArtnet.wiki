# ofxArtnetSender

Sends ArtNet data.

## Public Methods

* [ofxArtnetReciever](#constructor)
* [~ofxArtnetReciever](#desctructor)
* [setup](#setup)
* [enableThread](#enableThread)
* [disableThread](#disableThread)
* [sendArtnet](#sendArtnet)

### constructor
```c++
ofxArtnetSender()
```

***

### sestructor 
```c++
~ofxArtnetSender()
```

If the thread is running, it stops the thread and closes the connection.

***

### setup
Sets up UDP and opens a connection on the specified port.

```C++
void setup(const std::string& ipAdress, const std::uint16_t port = 6454);
```

 **Parameters:**

| Name | Type | Description |  
|:---|:---|:---|
| **ipAddress** | (string) | The destination IP Address |
| **port** | (uint16_t) | The destination port |

***

### enableThread
Enables the ArtNet thread at the specified framerate.
```c++
void enableThread(const float fps);
```
| Name | Type | Description |  
|:---|:---|:---|
| **fps** | (const float) | The thread framerate |

***

### disableThread
Disables the ArtNet thread.

```c++
void disableThread();
```

***

### sendArtnet

Send message data over ArtNet.

```c++
void sendArtnet(const ofxArtnetMessage& message);
```

| Name | Type | Description |  
|:---|:---|:---|
| **message** | (const ofxArtnetMessage&) | Reference to the ArtNet data to send |

## Protected Methods

### threadedFunction
While the thread is running, sends ArtNet data over UDP connection.

```c++
void threadedFunction();
```

