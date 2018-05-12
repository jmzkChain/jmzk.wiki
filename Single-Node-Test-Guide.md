# EVT Test Guide V2.0

## Fetch EVT Code
Frist you need to fetch `evt` source code here: https://github.com/everitoken/evt, you can run:
```
git clone https://github.com/everitoken/evt
git submodule update --init
```
This will fetch `evt` and submodules as well.

## Fetch and Build Dependencies
1. To compile `evt`, you need to use GCC Toolset 7.x. In CentOS7, you can install `devtoolset-7` to get it, which is included in `Centos Software Collections Repository`.
2. You need to use `yum` or `apt` to install these packages: `git` `autoconf` `automake` `libtool` `bzip2-devel` `openssl-devel` `gmp-devel` `python-devel` `lz4-devel` `libzstd-devel`.
3. You need to compile and install `CMAKE`, you can fetch it from here:  https://cmake.org/files/v3.10/cmake-3.10.2.tar.gz
4. You need to compile and install `Boost` library 1.66, you can get it from here: https://dl.bintray.com/boostorg/release/1.66.0/source/boost_1_66_0.tar.bz2)
```
./bootstrap
./b2 install
```
5. You need to compile and install `secp256k1-zkp`, you can clone repo from here: https://github.com/cryptonomex/secp256k1-zkp.git
6. You need to compile and install `gflags`, you can clone repo from here:  https://github.com/gflags/gflags.git, and you can build dynamic library instead of static library:
```
cmake /path/to/gflags -DBUILD_SHARED_LIBS=ON
```

After build all these libraries above, you can then build `evt`.
```
cmake /path/to/evt
make evtd evtc evtwd
```

## Programs
After built all these libraries above, there are three importants programs you would need to test on a standlone node. `evtd`, `evtwd` and `evtc`.
`evtd` is the main deamon program running the `evt` blockchian. And you can configure it to enable producer plugin to produce blocks.
`evtwd` is the wallet deamon program. Provide wallet and sign functions.
`evtc` is the program you will use to interact with the the deamon programs above. It's a CLI application and can communicate with `evtd` and `evtwd`.

## Start the Wallet Manager
In the first terminal windows, start `evtwd`, the wallet management application.
```
./evtwd --http-server-address 127.0.0.1:9999
```
If successful, `evtwd` will display some information, starting with:
```
1692293ms thread-0   wallet_plugin.cpp:41          plugin_initialize    ] initializing wallet plugin
1692293ms thread-0   http_plugin.cpp:141           plugin_initialize    ] host: 127.0.0.1 port: 9999 
1692294ms thread-0   http_plugin.cpp:144           plugin_initialize    ] configured http to listen on 127.0.0.1:9999
1692294ms thread-0   http_plugin.cpp:156           plugin_startup       ] start processing http thread
1692294ms thread-0   http_plugin.cpp:213           plugin_startup       ] start listening for http requests
1692294ms thread-0   http_plugin.cpp:218           plugin_startup       ] http io service exit
1692294ms thread-0   wallet_api_plugin.cpp:70      plugin_startup       ] starting wallet_api_plugin
```
It says the wallet is listening on 127.0.0.1:9999. This indicated `evtwd` is running correctly.

## Create a Default Wallet
Then we will use `evtc` to create the default wallet.
```
./evtc wallet create
```
`evtc` will prompt that it created the "default" wallet, and will provide a password for future wallet access. You need to keep the password seriously for future use. Here is an example of this output:
```
Creating wallet: default
Save password to use in the future to unlock this wallet.
Without password imported keys will not be retrievable.
"PW5KFv4tQfhf8bWwePqrmPM2QbcTTTxUwDzg1bgmaJaHiquT9qeuC"
```
When creating "default" wallet, it will create a new key pair for you. You can see your default key by typing this:
```
./evtc wallet keys
```
Here's an example output:
```
[[
    "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
    "5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3"
  ]
]
```
If you want to generate new key, you can type this:
```
./evtc create key
```
You will get like:
```
Private key: 5K8N8MZfkzdE4iaMVqR2btgTMM4MTWNAjyVJQjN8Zw1EWmXsW52
Public key: EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK
```
Then you can import new key to your wallet:
```
./evtc wallet import 5K8N8MZfkzdE4iaMVqR2btgTMM4MTWNAjyVJQjN8Zw1EWmXsW52
```
Key will be imported like this:
```
imported private key for: EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK
```
## Create New Domain
You can either test on your test node or our public test node.
Our test node address is on: `hk0.test.everitoken.io:8801`.

You can also start your own local test node, simplily run:
```
./evtd
```
This will start a local test node at `127.0.0.1:8888`.
You can use `evtc` to play with either our test node or your own then.

First you may want to create a new domain for yourself.
You don't need to provide any permission definitions, `evtc` will help you to create default configuration for each permission and you can change them later.

You can simply create new domain by type like this on our test node:
```
./evtc -u http://hk0.test.everitoken.io:8801 domain create cookie EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK
```
Great! You just created a new domain named `cookie`! And `EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK` is `test` domian's issuer.

You will get the ouput like this:
```
{
  "transaction_id": "1c21d35ff4587f81310097c71ba5c59a91f35cc848636d197fd7fcb53f05609d",
  "processed": {
    "status": "executed",
    "id": "1c21d35ff4587f81310097c71ba5c59a91f35cc848636d197fd7fcb53f05609d",
    "action_traces": [{
        "act": {
          "name": "newdomain",
          "domain": "domain",
          "key": "76630965817178697547828001991383056384",
          "data": {
            "name": "cookie",
            "issuer": "EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK",
            "issue": {
              "name": "issue",
              "threshold": 1,
              "authorizers": [{
                  "ref": "[A] EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK",
                  "weight": 1
                }
              ]
            },
            "transfer": {
              "name": "transfer",
              "threshold": 1,
              "authorizers": [{
                  "ref": "[G] OWNER",
                  "weight": 1
                }
              ]
            },
            "manage": {
              "name": "manage",
              "threshold": 1,
              "authorizers": [{
                  "ref": "[A] EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK",
                  "weight": 1
                }
              ]
            }
          },
          "hex_data": "0000000000000000000000005196a639000215cfdc5548c99e5f80ff233983b3fc600da09cec5ede6258eb36c2341fbc5b750000000000a531760100000001000000000215cfdc5548c99e5f80ff233983b3fc600da09cec5ede6258eb36c2341fbc5b7566d495000000000100000000572d3ccdcd010000000101000000000000000000000000000000000000000000000000000000000000000000000000000000000000000100000000002866a6910100000001000000000215cfdc5548c99e5f80ff233983b3fc600da09cec5ede6258eb36c2341fbc5b7566d495000000000100"
        },
        "console": "",
        "_profiling_us": 699
      }
    ],
    "packed_trx_digest": "f3e3db6ff916ee3f0b64ac6456e1812983af502933945cf0c96d6bd19e64b5f5",
    "region_id": 0,
    "cycle_index": 0,
    "shard_index": 0,
    "_profiling_us": 747,
    "_setup_profiling_us": 211
  }
}
```

You can now query the domain you just created!
```
./evtc -u http://hk0.test.everitoken.io:8801 get domain cookie
```
This will get:
```
{
  "name": "cookie",
  "issuer": "EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK",
  "issue_time": "2018-05-11T05:32:11",
  "issue": {
    "name": "issue",
    "threshold": 1,
    "authorizers": [{
        "ref": "[A] EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK",
        "weight": 1
      }
    ]
  },
  "transfer": {
    "name": "transfer",
    "threshold": 1,
    "authorizers": [{
        "ref": "[G] OWNER",
        "weight": 1
      }
    ]
  },
  "manage": {
    "name": "manage",
    "threshold": 1,
    "authorizers": [{
        "ref": "[A] EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK",
        "weight": 1
      }
    ]
  }
}
```
You can see the detail of the `cookie` domain. It has three permissions: `issue`, `transfer` and `manage`. Each permission are defined in default value.

For `issue` and `manage` permissions, there's only one authorizer, and as you see above it's the issuer(aka. `EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK`). This means only issuer can issue tokens in this domain or manage it.

And for `transfer` permission, it also has only one authorizer. It refers to one special group: `OWNER` group. It means only the owner(s) of each token can transfer their own tokens.
## Create New Group
Then you may want to define a new group. You can define group using a json file, for excample:
```
{
    "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
    "root": {
        "threshold": 6,
        "nodes": [
            {
                "threshold": 1,
                "weight": 3,
                "nodes": [
                    { "weight": 1, "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV" },
                    { "weight": 1, "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX" }
                ]
            },
            { "weight": 3, "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX" },
            {
                "threshold": 1,
                "weight": 3,
                "nodes": [
                    { "weight": 1, "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV" },
                    { "weight": 1, "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX" }
                ]
            }
        ]
    }
}
```
Save as `g.json` file, and it defines a simple group, with height of group-tree is 3.

You can create this group by typing:
```
./evtc -u http://hk0.test.everitoken.io:8801 group create g.json
```
You will see output:
```
{
  "transaction_id": "69b9868079711a95afc31fa770aab7a55052908b748503e305151b52da7cd5c2",
  "processed": {
    "status": "executed",
    "id": "69b9868079711a95afc31fa770aab7a55052908b748503e305151b52da7cd5c2",
    "action_traces": [{
        "act": {
          "name": "newgroup",
          "domain": "group",
          "key": "105258106516284157611009915088554714150",
          "data": {
            "id": "5jxXvjJ5MkAJ5NzRsa9emL",
            "group": {
              "id": "5jxXvjJ5MkAJ5NzRsa9emL",
              "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
              "root": {
                "type": "root",
                "threshold": 6,
                "weight": 0,
                "nodes": [{
                    "type": "branch",
                    "threshold": 1,
                    "weight": 3,
                    "nodes": [{
                        "type": "leaf",
                        "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
                        "weight": 1
                      },{
                        "type": "leaf",
                        "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
                        "weight": 1
                      }
                    ]
                  },{
                    "type": "leaf",
                    "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
                    "weight": 3
                  },{
                    "type": "branch",
                    "threshold": 1,
                    "weight": 3,
                    "nodes": [{
                        "type": "leaf",
                        "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
                        "weight": 1
                      },{
                        "type": "leaf",
                        "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
                        "weight": 1
                      }
                    ]
                  }
                ]
              }
            }
          },
          "hex_data": "2664043bdf2d21ff6bc3370353f92f4f2664043bdf2d21ff6bc3370353f92f4f0002c0ded2bc1f1305fb0faac5e6c03ee3a1924234985427b6167ca569d13df435cf0800000600010003000300010004000200030000000200000003000100060002000100000000000000010000000100000001000000030000000100000004000000050002c0ded2bc1f1305fb0faac5e6c03ee3a1924234985427b6167ca569d13df435cf0003c7e3ff0060d848bd31bf53daf1d5fed7d82c9b1121394ee15dcafb07e913a9700003c7e3ff0060d848bd31bf53daf1d5fed7d82c9b1121394ee15dcafb07e913a9700002c0ded2bc1f1305fb0faac5e6c03ee3a1924234985427b6167ca569d13df435cf0003c7e3ff0060d848bd31bf53daf1d5fed7d82c9b1121394ee15dcafb07e913a970"
        },
        "console": "",
        "_profiling_us": 460
      }
    ],
    "packed_trx_digest": "5ec2d405a73a9448b6b993949da2d7d04e38d3ce17ae80feaf4027cd93db9a77",
    "region_id": 0,
    "cycle_index": 0,
    "shard_index": 0,
    "_profiling_us": 520,
    "_setup_profiling_us": 248
  }
}
```
Then you will query this group by `group id`:
```
./evtc -u http://hk0.test.everitoken.io:8801 get group 5jxXvjJ5MkAJ5NzRsa9emL
```
or by `group key`
```
./evtc -u http://hk0.test.everitoken.io:8801 get group -k EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV
```
This will ouput:
```
{
  "id": "5jxXvjJ5MkAJ5NzRsa9emL",
  "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
  "root": {
    "type": "root",
    "threshold": 6,
    "weight": 0,
    "nodes": [{
        "type": "branch",
        "threshold": 1,
        "weight": 3,
        "nodes": [{
            "type": "leaf",
            "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
            "weight": 1
          },{
            "type": "leaf",
            "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
            "weight": 1
          }
        ]
      },{
        "type": "leaf",
        "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
        "weight": 3
      },{
        "type": "branch",
        "threshold": 1,
        "weight": 3,
        "nodes": [{
            "type": "leaf",
            "key": "EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV",
            "weight": 1
          },{
            "type": "leaf",
            "key": "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX",
            "weight": 1
          }
        ]
      }
    ]
  }
}
```
The group id is calculated by group key, you can get group id via its key by:
```
./evtc group getid EVT6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV
```
## Update Existing Domain
Then you can update permission with group taking part in.
For example we want to update the `issue` permission. We also defines it in json:
```
{
    "name": "issue",
    "threshold": 2,
    "authorizers": [
        { "ref": "[A] EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX", "weight": 1 },
        { "ref": "[G] 5jxXvjJ5MkAJ5NzRsa9emL", "weight": 1 }
    ]
}
```
Save it as ip.json
And type:
```
./evtc -u http://hk0.test.everitoken.io:8801 domain update cookie -i ip.json
```
This will update the `issue` permission of the `cookie` domain.
## Issue Tokens and Transfer
You can now issue some new tokens in `cookie` domain!
```
 ./evtc -u http://hk0.test.everitoken.io:8801 token issue cookie EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK --names t1 t2 t3
```
This will issue three tokens, which named `t1`, `t2` and `t3`, in `test` domain. And owner of them is `EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK`.
```
{
  "transaction_id": "0c09079ee3fa3acb0f0c737831a581aa8659727e73707664db8682df3ad1ac51",
  "processed": {
    "status": "executed",
    "id": "0c09079ee3fa3acb0f0c737831a581aa8659727e73707664db8682df3ad1ac51",
    "action_traces": [{
        "act": {
          "name": "issuetoken",
          "domain": "cookie",
          "key": "108870138489038716067584354081776336896",
          "data": {
            "domain": "cookie",
            "names": [
              "t1",
              "t2",
              "t3"
            ],
            "owner": [
              "EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK"
            ]
          },
          "hex_data": "0000000000000000000000005196a639030000000000000000000000000000307c0000000000000000000000000000407c0000000000000000000000000000507c01000215cfdc5548c99e5f80ff233983b3fc600da09cec5ede6258eb36c2341fbc5b75"
        },
        "console": "",
        "_profiling_us": 472
      }
    ],
    "packed_trx_digest": "b01ddc0f8bff539561291491aa6cd070b24bc94cbc2001a3f9f87ffcb92ec252",
    "region_id": 0,
    "cycle_index": 0,
    "shard_index": 0,
    "_profiling_us": 531,
    "_setup_profiling_us": 269
  }
}
```

To query one token detail, type:
```
 ./evtc -u http://hk0.test.everitoken.io:8801 get token cookie t2
```
Output:
```
{
  "domain": "cookie",
  "name": "t1",
  "owner": [
    "EVT546WaW3zFAxEEEkYKjDiMvg3CHRjmWX2XdNxEhi69RpdKuQRSK"
  ]
}
```

The owner of token can transfer the token:
```
./evtc -u http://hk0.test.everitoken.io:8801 token transfer cookie t1 EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX
```
This will transfer the `t1` in `test` domain to `EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX`.
```
{
  "transaction_id": "d8462df36a9a77370f8676a8e5f5bff81d4640bc23cd635d2024334b3e0ea34e",
  "processed": {
    "status": "executed",
    "id": "d8462df36a9a77370f8676a8e5f5bff81d4640bc23cd635d2024334b3e0ea34e",
    "action_traces": [{
        "act": {
          "name": "transfer",
          "domain": "cookie",
          "key": "165073501726539239966241539298565292032",
          "data": {
            "domain": "cookie",
            "name": "t1",
            "to": [
              "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX"
            ]
          },
          "hex_data": "0000000000000000000000005196a6390000000000000000000000000000307c010003c7e3ff0060d848bd31bf53daf1d5fed7d82c9b1121394ee15dcafb07e913a970"
        },
        "console": "",
        "_profiling_us": 83
      }
    ],
    "packed_trx_digest": "b4450976abb566a158d276d7cf31309610d1661fb32acda34775d26b5545ad87",
    "region_id": 0,
    "cycle_index": 0,
    "shard_index": 0,
    "_profiling_us": 121,
    "_setup_profiling_us": 248
  }
}
```
If you query again, you will see t1 is now belongs to `EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX`:
```
{
  "domain": "cookie",
  "name": "t1",
  "owner": [
    "EVT8MGU4aKiVzqMtWi9zLpu8KuTHZWjQQrX475ycSxEkLd6aBpraX"
  ]
}
```