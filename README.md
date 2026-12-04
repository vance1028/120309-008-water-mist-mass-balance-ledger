# 航展水雾演示的回液归属与场馆用水分摊

## 现场口径

meters 的 raw 为读数，seq 在表计 epoch 内有效；流量计在替换时换 epoch。valves 表示实际分支 open/close。pails 的 at 是现场时间，tank 与 tag 由确认记录关联，可合称。claims 的 paid 与 fallback-accepted 需展商实际确认；unconfirmed 只属拟订量。 transfers 的 confirmed-part 已从原桶实际划出，finished 是目的地到收。stands 的 quality 为设备允许的水标签。claims 的 fallback-accepted 记录已确认的节目替代。 reversed 是物料实回原桶，节目改约本身没有此效力。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 同时办理的现场资料

approved-window 是实际已认可的申请量与最迟完成时点。acceptsConfirmedPartial 表示可分段实收。canCombineSources 只准在各来源实际经过质量确认且物理转移能对应到本次来件时合用。position 和 quality 提供来源与质量事实，不证明已转移。availableSpan 和 duration 是两种运输资源共享的时窗及每次操作用时，同一运送工具不能在同一时段履行两笔操作。request 和 transferRef 把转移、认可与现场回流放回同一笔业务。d 中的 returnedUnits 是预计改约量，仍由实际 reversed 验证。
