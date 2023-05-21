To enable real-time notifications for various events such as user follows, comments, and likes on user-generated content, we have implemented a WebSocket connection between the client and the User Server. 

WebSocket is a communication protocol that provides full-duplex communication channels over a single TCP connection. Unlike traditional HTTP requests, WebSocket allows for continuous, bidirectional communication between the client and the server. This persistent connection eliminates the need for frequent polling or refreshing of the page, resulting in a more efficient and responsive notification system. 

With WebSocket, user A can receive instant updates whenever they are followed by user B or when their notes/posts receive comments or likes. The WebSocket connection ensures the timely delivery of notifications, enhancing the overall user experience and keeping users informed in real-time.


https://github.com/ASE-SpaghettiCode/Plan2Go/assets/49683560/e40bbdf0-fc09-4193-b834-371e450e4f54


https://github.com/ASE-SpaghettiCode/Plan2Go/assets/49683560/b6327201-35c7-4dce-9cb2-07d0e6f19f81


