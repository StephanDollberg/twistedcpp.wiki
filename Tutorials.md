### Tutorials
#### Creating and using protocols
To create a protocol you have inherit from another protocol via the [Curiously recurring template pattern] (https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern). This basically means to inherit from class that has your class as a template argument. Then you have to implement certain callback methods that will be called once data arrives on your socket.

If we have a look at the following example everything should become clear:


``` cpp
#include <twisted/reactor.hpp>
#include <twisted/basic_protocol.hpp>
#include <twisted/default_factory.hpp>

// CRTP happening here
struct echo_protocol : twisted::basic_protocol<echo_protocol> {
    // this message will be called once a certain amount of data received
    void on_message(const_buffer_iterator begin, const_buffer_iterator end) { 
        // use the send_message function to reply to your peer
        send_message(begin, end);
    }
};

int main() {
    // create a reactor/event loop
    twisted::reactor reac;
    // listen on tcp port 50000 with your echo protocol
    reac.listen_tcp(50000, twisted::default_factory<echo_protocol>());
    // we could add more protocols here
    // run all your protocols
    reac.run();
}
```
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