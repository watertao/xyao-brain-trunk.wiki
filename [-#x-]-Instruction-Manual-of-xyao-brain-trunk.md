**xyao-brain-trunk** is a brain module of [wechaty-plugin-xyao](https://github.com/watertao/wechaty-plugin-xyao), it provides common features, such as setting up a notification, connecting rooms, playing dice , etc...

# brain identifier
`x`

> note：A prefix should be append add before instruction, e.g.  `x:notify`

# Supported Instructions

### _notify_
`room & whisper` `everyone`

设置提醒。
私聊发送的指令，将会在私聊窗口提醒，而群组内发送的指令在群组内 @ 发送者提醒。

``` bash
# 30 分钟后提醒我喝水
notify -d 30 hey，你该喝水了！

# 到 10：30 提醒我参加会议
notify -t 10:30 该去开会了！

# 每周一和周五9：00提醒我登录工时日志
notify -t 9:00 -w 1,5 该登记工时了
```


### _dice_
`room & whisper` `everyone`

掷骰子。
返回1到6点。成绩默认保留30分钟。

``` bash
# 掷骰子
dice

# 按大小和投掷时间顺序列出群组内各掷骰者的成绩
dice -l

```

