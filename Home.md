# Introduction

node-red-biglib is a library module for my project of big nodes.
These big nodes are replacement or new nodes for node-red. They all have multiple features sur as

* **designed to work with blocks of data** that means big volume. This feature implies control messages as a csv parser needs to know where is the first line while receiving multiple blocks
* **visually** able to give **their status** as working with a lot of data may takes some time
* always have **a second output for control messages**. These messages are used to tell other big nodes what's happening but also to give statistics while running such as duration, start time, number of records, actual configuration and so on
* They all are able to work as **filters** (i.e. they receive data, they transform data and they send data) or as a **generator** (i.e. they are the starting point of a data feed)

