# ofxArtnetReceiver

Recieves ArtNet data.

## Public Methods

* [ofxArtnetReciever](#constructor)
* [~ofxArtnetReciever](#desctructor)
* [setup](#setup)
* [hasMessage](#hasMessage)
* [getData](#getData)
* [getNextData](#getNextData)

### constructor
```c++
ofxArtnetReciever()
```

***

### sestructor 
```c++
~ofxArtnetReciever()
```

If the thread is running, it stops the thread and closes the connection.

***

### setup
```C++
void setup(const unit16_t port = 6454);
```
Sets up UDP and opens a connection on the specified port.
***

### hasMessage
```c++
bool hasMessage() const;
```

Returns true if there is an ArtNet message on the specified port.

***

### getData
```c++
void getData(ofxArtnetMessage& m);
```

Takes a refrence to an instance of `ofxArtnetMessage` and assigns it to the data received from ArtNet. Loops through all current messages.

***

### getNextData
```c++
void getNextData(ofxArtnetMessage& m);
```

Takes a refrence to an instance of `ofxArtnetMessage` and assigns it to the data received from ArtNet. Similar to `getData`, but only assigns the first message.

## Protected Methods

### threadedFunction
```c++
void threadedFunction();
```

While the thread is running, monitors UDP connection for incoming ArtNet data.