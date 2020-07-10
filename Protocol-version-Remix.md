```
PROTOCOL

seperator: ::!!::

all messages have a chat_token to help identify the sender

all commands are \00 (null byte) terminated

any arrays returned are \n (newline) delimited

TO SERVER

SIGNON::!!::handle::!!::password handle - your name password - optional password to get a chat_token

GETHANDLES::!!::chat_token handles - online handles

GETBUFFER::!!::chat_token return the scrollback in text or a blank string if disabled

MESSAGE::!!::message::!!::chat_token message - what to say

SIGNOFF::!!::chat_token exit the system.. should be able to detect and close a dead handle...

PING::!!::chat_token Register a Ping with the server, tell the server that you wanna use connection management Opt-in

PUBKEY::!!::public_key::!!::chat_token Tell the server your public key, so it can be shared

PRIVMSG::!!::handle::!!::message::!!::chat_token Send a private, E2E encrypted message to a user

GETPUBKEYS::!!::chat_token Get all users public keys

TO CLIENT

TOKEN::!!::chat_token::!::handle chat_token - your chat token, used to talk handle - your handle on the server

BUFFER::!!::buffer buffer - the scrollback

HANDLES::!!::handles handles - the handles online

JOIN::!!::handle handle - who just joined

LEAVE::!!::handle handle - who just exited

SAY::!!::handle::!!::message handle - who said it message - what was said

PONG::!!::handles handles - the handles online

PUBKEY::!!::public_key::!!::handle which public key to use for sending encrypted PRIVMSGs to this handle

PRIVMSG::!!::handle::!!::encypted_message sent to client when PRIVMSG'd, encrypted with their public key

CANVAS::!!::canvas_size (ie 1280x800) Open a shared drawing window on user's screen or just set the size and let them open later (size is fixed)

POINT::!!::x::!!::y::!!::mouse_is_dragging::!!::red::!!::green::!!::blue::!!::line_width::!!::username Add the point at x,y to canvas, connecting to last point is mouse_is_dragging is true, setting the color RGB(red, green, blue) and line width Int(line_width) to the canvas in username's layers and redraw
```