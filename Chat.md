# Online chat
người dùng sẽ có giá trị check để kiểm tra xem người dùng có online hay không, nếu người dùng vào trang để chat thì socket io sẽ phát tín hiệu ONLINE cho server đồng thời gửi id theo. Server sẽ cập nhật trạng thái cho user đó là online 
và lưu giá trị id user đó vào 1 dictionary để xử lý sau

###CLIENT

`socket.emit("ONLINE", {
            userId: this.props.user.id
        });`

### SERVER

`socket.on("ONLINE", function (data) {`
            `User.findById(data.userId).then(function (result) {`
                `result.check = true;`
                `result.save();`

                `user[socket.id] = result.id;`

            `})`
        `});`

