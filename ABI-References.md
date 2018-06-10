## Overview
The ABI defines the application interface interactive with the blockchain. Applications can use JSON RPC to communicate with everiToken. For the API references, you can check this [document](https://github.com/everitoken/evt/wiki/API-References). This document will expand the details of `action` definition.

In EVT, one transaction consists of multiple actions. Each action represents one event in the blockchain. The structure of an action is defined like below:
```
{
    "name": "xxx",
    "domain": "...",
    "key": "...",
    "data": { ... }
}
```

Each action first has one field `name` which indicates its type. And `domain` and `key` fields specify where this action is applied to.
`data` field of an action defines the event details and according to the different type of actions(aka. different names), each action has its own specific structure of data, which is also named `abi`.

## Base Types
Before describing the ABI for each action, it's needed to introduce some base types. Base types are the basic types that EVT RPC interface supports. The table below is all the base types definitions.

| Type Name | Description | Additional |
|-----------|-------------|------------|
| bool | 8-bits unsigned integer | `0` for false, other for true |
| int8 | 8-bits signed integer |  |
| uint8 | 8-bits unsigned integer | |
| int16 | 16-bits signed integer | |
| uint16 | 16-bits unsigned integer | |
| int32 | 32-bits signed integer | |
| uint32 | 32-bits unsigned integer | |
| int64 | 64-bits signed integer | |
| uint64 | 64-bits unsigned integer | |
| uint128 | 128-bits unsigned integer | |
| bytes | binary data represented in hex format | `0000abcd` represents for a 64-bits binary data |
| string | UTF-8 encoding string |
| public_key | ECC public key with `EVT` prefix | e.g. See __#1__ below |
| signature | ECC signature | e.g. See __#2__ below |
| name | A string encoded into a 64-bits value | Max length: 13 chars and value range: `[0-9a-z.]` |
| name128 | A string encoded into a 128-bits value | Max length: 21 chars and value range: `[0-9A-Za-z.-]` |
| authorizer_ref | Reference to a authorizer | Valid authorizer including an account, a group or special `OWNER` group |
| group | Authorize group tree | See `group` type section below |
* __#1__: `EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX`
* __#2__: `SIG_K1_JzrdhWW46N5nFUZzTUmhg2sK4nKNGktPz2UdRz9bSAP5pY4nhicKWCuo6Uc6U7KBBwD8VfjsSxzHWT87R41xMaubnzMq8w`

These are all the base types and ABIs are built on these types.

### `authorizer_ref` Type
For the `authorizer_ref`, it's a reference to one authorizer. Current valid authorizer including an account, a group or special `OWNER` group (aka. owners field in one token).
All the three formats will describe below:
1. Refs to an account named 'evtaccount', it starts with `[A]`: `[A] evtaccount`.
2. Refs to a group named 'evtgroup', it starts with `[G]`: `[G] evtgroup`.
3. Refs to `OWNER` group, it's just: `[G] OWNER`.

### `group` Type
A authorizer group is a tree structure, each leaf node is a reference to one authorizer and also attached with a weight and non-leaf nodes behaves a `switch`, it has a threshold value, and only turned on if the sum of weights of all the authorized child nodes large than its threshold value. So a non-leaf node also has a weight value and a root node only has threshold value.

A sample group defined as below:
```
{
    "name": "testgroup",
    "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
    "root": {
        "threshold": 6,
        "nodes": [
            {
                "threshold": 1,
                "weight": 3,
                "nodes": [
                    {
                        "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
                        "weight": 1
                    },
                    {
                        "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
                        "weight": 1
                    }
                ]
            },
            {
                "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
                "weight": 3
            },
            {
                "threshold": 1,
                "weight": 3,
                "nodes": [
                    {
                        "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
                        "weight": 1
                    },
                    {
                        "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
                        "weight": 1
                    }
                ]
            }
        ]
    }
}
```
This sample group has the name `testgroup` and key `EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV`. Threshold of root node is 6 and it has three child nodes, with the weight is all the value of 3.
