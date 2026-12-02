---
publish: true
title: 「MySQL是怎样使用的&运行的&运维内参」学习笔记
created: 2023-01-12 15:44:50
modified: 2026-12-02T14:38:01.127Z
published: 2026-12-02T14:38:01.127Z
tags:
source:
  - https://book.douban.com/subject/35670862/
  - https://book.douban.com/subject/35231266/
  - https://relph1119.github.io/mysql-learning-notes/#/
  - https://time.geekbang.org/column/intro/139
---

- const：在主键列或者唯一二级索引列和一个常数进行等值比较
- ref：搜索条件为二级索引列与常数等值比较，采用二级索引来执行查询的访问方法
- ref\_or\_null：ref的情况，同时还要查值NULL
- range：利用索引进行范围匹配的访问方法
- index：遍历二级索引记录，不用进行回表的执行方式
- all：直接扫描聚簇索引
- eq\_ref：对被驱动表使用主键值或者唯一二级索引列的值进行等值查找的查询执行方式
