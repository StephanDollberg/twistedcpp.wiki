### Tutorials
#### Creating and using protocols
To create a protocol you have inherit from another protocol via the [Curiously recurring template pattern] (https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern). This basically means to inherit from class that has your class as a template argument. Then you have to implement certain callback methods that will be called once data arrives on your socket.

If we have a look at the following example everything should become clear:


``` cpp
#include <twisted/reactor.hpp>
#include <twisted/basic_protocol.hpp>
#include <twisted/default_factory.hpp>

// [1] CRTP happening here
struct echo_protocol : twisted::basic_protocol<echo_protocol> {
    // [2] this message will be called once a certain amount of data received
    void on_message(const_buffer_iterator begin, const_buffer_iterator end) { 
        // [3] use the send_message function to reply to your peer
        send_message(begin, end);
    }
};

int main() {
    // [4] create a reactor/event loop
    twisted::reactor reac;
    // [5] listen on tcp port 50000 with your echo protocol
    reac.listen_tcp(50000, twisted::default_factory<echo_protocol>());
    // we could add more protocols here
    // [6] run all your protocols
    reac.run();
}
```
We see a lot of stuff going on here. [1] shows the basic struct/class definition on how to defined a protocol. We inherit from the most basic protocol - the `basic_protocol`. The `basic_protocol` will call the `on_message(const_buffer_iterator, const_buffer_iterator)` function whenever data is available on your connection. The the two iterators build the range that contains the data that was received [2]. In [3] we see how to reply data - by using the `send_message(iterator, iterator)` function. The two iterators here build the range that will be sent. In this example we simply send the data we received back to the sender - a simple echo protocol.

To get our event loop running we need a reactor [4]. In [5] we tell our reactor on which ports we want to listen and which protocol should be used for each port. We also see that we pass a factory. Factories will be used to create instances of your protocol. In the next chapter factories will be explained more in depth. Finally we tell our event loop to run and accept connections [6].

#### Factories

#### Transport Types

#### Using deferreds - aka async callbacks 

#### Using predefined protocols

##### Basic Protocol

##### Line Receiver

##### Byte Receiver

#### Advanced
##### Creating non-leaf protocols

##### Using the protocol_core

##### Mixed Receiver