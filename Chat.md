# Online chat
## By: Trần Thanh Phán (1312415)
người dùng sẽ có giá trị check để kiểm tra xem người dùng có online hay không, nếu người dùng vào trang để chat thì socket io sẽ phát tín hiệu ONLINE cho server đồng thời gửi id theo. Server sẽ cập nhật trạng thái cho user đó là online 
và lưu giá trị id user đó vào 1 dictionary để xử lý sau
## ONLINE
### CLIENT
````
socket.emit("ONLINE", {
            userId: this.props.user.id
        });
````
### SERVER
````
socket.on("ONLINE", function (data) {
            User.findById(data.userId).then(function (result) {
                result.check = true;
                result.save();
                user[socket.id] = result.id;

            })
        });
````
Sau đó client sẽ phát tín hiệu join cho tất cả phòng mà client đã kết bạn các phòng này sẽ cập nhật thông tin online của phòng đó
### CLIENT
````
this.props.user.friends.map((friend) => {
            if (friend.check) {
                socket.emit("JOIN", {
                    id: friend.messageRoomId.toString()
                });
            }
        });
````
### SERVER
````
socket.on("JOIN", function (data) {
            socket.join(data.id);
            socket.broadcast.to(data.id).emit('UPDATE_USER_ONLINE');
        });
````
### CLIENT
````
socket.on('UPDATE_USER_ONLINE', () => {
            this.props.actions.fetchOnlineStatus();
        });
````
## THÔNG BÁO VÀ TIN NHẮN MỚI
người dùng khi load trang này cũng nhận được thông báo các tin nhắn mà người dùng chưa xem và trạng thái online của bạn mình 

````
    componentDidMount() {
        this.props.actions.fetchStatus();
        this.props.actions.fetchOnlineStatus();
    }
````
Khi người dùng click vào phòng nào thì chat pop up sẽ load các  message phòng đó và cập nhật state phòng đang mở và phát ra tín hiêu FETCH_CHAT_ROOM cho server 
Tất cả xử lý qua API gửi về server
### CLIENT
````
                                       onClick={(e) => {
                                                var data = {
                                                    id: friend.messageRoomId,
                                                    socket: socket,
                                                    user: this.props.state.online.id,
                                                    friend: friend.toUserId
                                                };
                                                this.props.actions.fetchChatRoom(data);
                                            }}>
````
````
export const fetchChatRoom = payload => {
  const url = "/message/" + payload.id.toString();
  return function(dispatch) {
    axios.get(url).then(function(response) {
      dispatch({
        type: "FETCH_CHAT_ROOM",
        payload: response
      });
      console.log(payload);
      payload.socket.emit("LOAD_CHAT_ROOM", {
        user: payload.user,
        friend: payload.friend,
        room: payload.id.toString()
      });
    });
  };
};
````
server nhận được thông báo LOAD_CHAT_ROOM sẽ xóa các thông báo cho người dùng đó ở phòng đó và phát ra STATUS_CHANGE cho client cập nhật thông báo 
### SERVER
````
socket.on("LOAD_CHAT_ROOM", function (data) {
            MessageStatus.findOne({
                where: {
                    userId: data.user,
                    fromUserId: data.friend
                }
            }).then(function (messageStatus) {
                if (messageStatus) {
                    messageStatus.number = 0;
                    messageStatus.save().then(function () {
                        io.to(data.room.toString()).emit("STATUS_CHANGE", {
                            room: data.room
                        })
                    })
                }
            })
        });
````
Khi người dùng thêm tin nhắn mới sẽ gửi qua socket các thông tin đó
### CLIENT
````
handlesubmit(e) {
        if (e.which == 13 && !e.shiftKey) {
            e.preventDefault();
            this.props.socket.emit("NEW_MESSAGE", {
                text: e.target.value,
                userId: this.props.data.session.id,
                name: this.props.data.session.name,
                avatar: this.props.data.session.avatar,
                id: this.props.data.id,
                friend: this.props.data.friend.id
            });
            e.target.value = "";
        }
    }
````
server nhận được thông tin này sẽ lưu message xuống và tạo 1 thông báo cho người dùng đó sau đó phát ra tín hiệu CREATED_MESSAGE và thông tin message cùng với CREATED_MESSAGE_STATUS và các thông báo cho người dùng đó về lại client
### SERVER
````
socket.on("NEW_MESSAGE", function (data) {
            var message = Message.build({});
            message.userId = parseInt(data.userId);
            message.text = data.text;
            message.messageRoomId = data.id;
            message.save()
                .then(function () {
                    return MessageStatus.findOne({
                        where: {
                            userId: data.friend,
                            fromUserId: parseInt(data.userId)
                        }
                    });

                })
                .then(function (messageStatus) {
                    if (messageStatus) {
                        messageStatus.number += 1;
                    } else {
                        messageStatus = MessageStatus.build({
                            number: 1,
                            userId: data.friend,
                            inMessageRoomId: data.id,
                            fromUserId: parseInt(data.userId)
                        });
                    }
                    return messageStatus.save()
                })
                .then(function () {
                    io.to(data.id.toString()).emit("CREATED_MESSAGE", {
                        name: data.name,
                        avatar: data.avatar,
                        createdAt: message.createdAt,
                        text: message.text,
                        id: data.id,
                        fromUserId: parseInt(data.userId)
                    });
                    socket.broadcast.to(data.id.toString()).emit("CREATED_MESSAGE_STATUS")
                })

        });
````
client nhận được CREATED_MESSAGE nếu như ở đúng phòng đó sẽ cập nhật thêm 1 tin nhắn mới
### CLIENT
````
 socket.on('CREATED_MESSAGE', (data) => {
            if (this.props.state.chat && this.props.state.chat.id === data.id) {
                this.props.actions.newMessage(data)
            }
}
````
client nhận được CREATED_MESSAGE_STATUS sẽ phát ra tín hiệu LOAD_CHAT_ROOM cho chính phòng đang ở nếu như thông báo này cho phòng đó thì sẽ xóa như trên
### CLIENT
````
socket.on('CREATED_MESSAGE_STATUS', () => {
            if (this.props.state.chat) {
                socket.emit("LOAD_CHAT_ROOM", {
                    user: this.props.state.chat.session.id,
                    friend: this.props.state.chat.friend.id,
                    room: this.props.state.chat.id.toString()
                });
            }
        });
````
## OFFLINE
khi socket disconnect server sẽ lấy id của socket tìm id user offline đó nhờ vào dictionary lưu ở trên
````
socket.on('disconnect', function () {
            var id = user[socket.id];
            delete user[socket.id];

            User.findOne({
                where: {
                    id: id
                },
                include: [{
                    model: Friend,
                    as: "friends",
                    foreignKey: "userId"
                }]
            }).then(function (user) {
                if (user) {
                    user.check = false;
                    user.save().then(function () {
                        user.friends.map(function (friend) {
                            if (friend.check) {
                                socket.broadcast.to(friend.messageRoomId.toString()).emit('UPDATE_USER_ONLINE');
                            }
                        })
                    });
                }
            })
        })

    })
````