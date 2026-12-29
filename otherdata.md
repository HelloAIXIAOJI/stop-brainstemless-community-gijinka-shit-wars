# 其他文本数据归档

由于哔哩哔哩的限制，我无法在哔哩哔哩的任何正常的客户端中获取原始发布时间，哔哩哔哩客户端仅显示最后修改时间。因此出此下策，使用对应的API获取最原始的发布时间。

## https://api.bilibili.com/x/polymer/web-dynamic/v1/detail?id=1284592506036551686

```json
{
  "code": 0,
  "message": "0",
  "data": {
    "item": {
      "id_str": "1284592506036551686",
      "type": "DYNAMIC_TYPE_DRAW",
      "basic": {
        "rid_str": "419768221",
        "comment_type": 11,
        "comment_id_str": "419768221",
        "like_icon": {
          "id": "0",
          "start_url": "",
          "action_url": "",
          "end_url": ""
        },
        "in_audit": false,
        "is_only_fans": false,
        "editable": false,
        "open_app_extra": "",
        "jump_url": "",
        "aigc": false
      },
      "visible": true,
      "modules": {
        "module_tag": null,
        "module_author": {
          "type": "AUTHOR_TYPE_NORMAL",
          "avatar": {
            "container_size": {
              "width": 1.35,
              "height": 1.35
            },
            "layers": [],
            "fallback_layers": {
              "group_id": "",
              "layers": [
                {
                  "layer_id": "",
                  "visible": true,
                  "general_spec": {
                    "pos_spec": {
                      "coordinate_pos": 2,
                      "axis_x": 0.675,
                      "axis_y": 0.675
                    },
                    "size_spec": {
                      "width": 1,
                      "height": 1
                    },
                    "render_spec": {
                      "opacity": 1
                    }
                  },
                  "layer_config": {
                    "tags": {
                      "AVATAR_LAYER": {
                        "config_type": 0
                      },
                      "GENERAL_CFG": {
                        "config_type": 1,
                        "general_config": {
                          "web_css_style": {
                            "borderRadius": "50%"
                          }
                        }
                      }
                    },
                    "is_critical": true,
                    "allow_over_paint": false,
                    "layer_mask": null
                  },
                  "resource": {
                    "res_type": 3,
                    "res_image": {
                      "image_src": {
                        "src_type": 1,
                        "placeholder": 6,
                        "remote": {
                          "url": "https://i0.hdslb.com/bfs/face/1968204dfe215e03036b24ff43914ce507c58711.jpg",
                          "bfs_style": "widget-layer-avatar"
                        }
                      }
                    }
                  }
                },
                {
                  "layer_id": "",
                  "visible": true,
                  "general_spec": {
                    "pos_spec": {
                      "coordinate_pos": 1,
                      "axis_x": 0.8,
                      "axis_y": 0.8
                    },
                    "size_spec": {
                      "width": 0.416666666666667,
                      "height": 0.416666666666667
                    },
                    "render_spec": {
                      "opacity": 1
                    }
                  },
                  "layer_config": {
                    "tags": {
                      "GENERAL_CFG": {
                        "config_type": 1,
                        "general_config": {
                          "web_css_style": {
                            "background-color": "rgb(255,255,255)",
                            "border": "2px solid rgba(255,255,255,1)",
                            "borderRadius": "50%",
                            "boxSizing": "border-box"
                          }
                        }
                      },
                      "ICON_LAYER": {
                        "config_type": 0
                      }
                    },
                    "is_critical": false,
                    "allow_over_paint": false,
                    "layer_mask": null
                  },
                  "resource": {
                    "res_type": 3,
                    "res_image": {
                      "image_src": {
                        "src_type": 2,
                        "placeholder": 0,
                        "local": 4
                      }
                    }
                  }
                }
              ],
              "group_mask": null,
              "is_critical_group": true
            },
            "mid": "31107135"
          },
          "face": "https://i0.hdslb.com/bfs/face/1968204dfe215e03036b24ff43914ce507c58711.jpg",
          "face_nft": false,
          "nft_info": null,
          "name": "机动战队官方",
          "name_render": null,
          "label": "",
          "mid": 31107135,
          "jump_url": "//space.bilibili.com/31107135/dynamic",
          "following": false,
          "pub_ts": "1797930900",
          "pub_time": "2026年12月22日 17:15",
          "pub_action": "",
          "pub_location_text": "",
          "pendant": {
            "pid": 0,
            "name": "",
            "image": "",
            "expire": "0",
            "image_enhance": "",
            "image_enhance_frame": "",
            "n_pid": "0"
          },
          "vip": {
            "type": 2,
            "status": 1,
            "due_date": "1806336000000",
            "vip_pay_type": 1,
            "theme_type": 0,
            "label": {
              "path": "http://i0.hdslb.com/bfs/vip/label_annual.png",
              "text": "年度大会员",
              "label_theme": "annual_vip",
              "text_color": "#FFFFFF",
              "bg_style": 1,
              "bg_color": "#FB7299",
              "border_color": "",
              "use_img_label": true,
              "img_label_uri_hans": "",
              "img_label_uri_hant": "",
              "img_label_uri_hans_static": "https://i0.hdslb.com/bfs/vip/8d4f8bfc713826a5412a0a27eaaac4d6b9ede1d9.png",
              "img_label_uri_hant_static": "https://i0.hdslb.com/bfs/activity-plat/static/20220614/e369244d0b14644f5e1a06431e22a4d5/VEW8fCC0hg.png"
            },
            "avatar_subscript": 1,
            "nickname_color": "#FB7299",
            "role": "3",
            "avatar_subscript_url": "",
            "tv_vip_status": 0,
            "tv_vip_pay_type": 0,
            "tv_due_date": "1772899200",
            "avatar_icon": {
              "icon_type": 1,
              "icon_resource": {
                "type": 0,
                "url": ""
              }
            }
          },
          "official_verify": {
            "type": 1,
            "desc": ""
          },
          "decorate": null,
          "decoration_card": null,
          "is_top": false,
          "icon_badge": null,
          "views_text": "",
          "official": null,
          "more": null,
          "decorate_card": null,
          "identity_badges": [],
          "cobuild_badge": null
        },
        "module_more": {
          "rcmd_text": "",
          "three_point_items": [
            {
              "label": "举报",
              "type": "THREE_POINT_REPORT",
              "params": {

              },
              "modal": null,
              "jump_url": ""
            }
          ]
        },
        "module_dispute": null,
        "module_dynamic": {
          "topic": {
            "id": "1353658",
            "name": "机动战队全新机师【鲸歌】",
            "jump_url": "https://m.bilibili.com/topic-detail?topic_id=1353658&topic_name=%E6%9C%BA%E5%8A%A8%E6%88%98%E9%98%9F%E5%85%A8%E6%96%B0%E6%9C%BA%E5%B8%88%E3%80%90%E9%B2%B8%E6%AD%8C%E3%80%91"
          },
          "desc": null,
          "major": {
            "type": "MAJOR_TYPE_DRAW",
            "none": null,
            "blocked": null,
            "archive": null,
            "pgc": null,
            "courses": null,
            "draw": {
              "items": [
                {
                  "src": "http://i0.hdslb.com/bfs/new_dyn/0a68e3f4def9d99967568126cb9546a531107135.png",
                  "width": "1920",
                  "height": "1080",
                  "size": "3763",
                  "live_src": "",
                  "tags": []
                }
              ],
              "id": "419768221"
            },
            "article": null,
            "music": null,
            "common": null,
            "upower_common": null,
            "live": null,
            "live_rcmd": null,
            "medialist": null,
            "subscription": null,
            "ugc_season": null,
            "subscription_new": null,
            "opus": null
          },
          "additional": null
        },
        "module_extend": null,
        "module_stat": {
          "forward": {
            "status": false,
            "count": 861,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "comment": {
            "status": false,
            "count": 7549,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "like": {
            "status": false,
            "count": 3614,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "coin": null,
          "favorite": null
        },
        "module_interaction": null,
        "module_share_info": null,
        "module_fold": null
      },
      "orig": null
    }
  },
  "ttl": 1
}
```


## https://api.bilibili.com/x/polymer/web-dynamic/v1/detail?id=1284684173523550211

```json
{
  "code": 0,
  "message": "0",
  "data": {
    "item": {
      "id_str": "1284684173523550211",
      "type": "DYNAMIC_TYPE_DRAW",
      "basic": {
        "rid_str": "419811171",
        "comment_type": 11,
        "comment_id_str": "419811171",
        "like_icon": {
          "id": "0",
          "start_url": "",
          "action_url": "",
          "end_url": ""
        },
        "in_audit": false,
        "is_only_fans": false,
        "editable": false,
        "open_app_extra": "",
        "jump_url": "",
        "aigc": false
      },
      "visible": true,
      "modules": {
        "module_tag": null,
        "module_author": {
          "type": "AUTHOR_TYPE_NORMAL",
          "avatar": {
            "container_size": {
              "width": 1.375,
              "height": 1.375
            },
            "layers": [],
            "fallback_layers": {
              "group_id": "",
              "layers": [
                {
                  "layer_id": "",
                  "visible": true,
                  "general_spec": {
                    "pos_spec": {
                      "coordinate_pos": 2,
                      "axis_x": 0.6875,
                      "axis_y": 0.6875
                    },
                    "size_spec": {
                      "width": 0.787,
                      "height": 0.787
                    },
                    "render_spec": {
                      "opacity": 1
                    }
                  },
                  "layer_config": {
                    "tags": {
                      "AVATAR_LAYER": {
                        "config_type": 0
                      },
                      "GENERAL_CFG": {
                        "config_type": 1,
                        "general_config": {
                          "web_css_style": {
                            "borderRadius": "50%"
                          }
                        }
                      }
                    },
                    "is_critical": true,
                    "allow_over_paint": false,
                    "layer_mask": null
                  },
                  "resource": {
                    "res_type": 3,
                    "res_image": {
                      "image_src": {
                        "src_type": 1,
                        "placeholder": 6,
                        "remote": {
                          "url": "https://i1.hdslb.com/bfs/face/6b564631408efc768839b3d0f9065efc63546af2.jpg",
                          "bfs_style": "widget-layer-avatar"
                        }
                      }
                    }
                  }
                },
                {
                  "layer_id": "",
                  "visible": true,
                  "general_spec": {
                    "pos_spec": {
                      "coordinate_pos": 2,
                      "axis_x": 0.6875,
                      "axis_y": 0.6875
                    },
                    "size_spec": {
                      "width": 1.375,
                      "height": 1.375
                    },
                    "render_spec": {
                      "opacity": 1
                    }
                  },
                  "layer_config": {
                    "tags": {
                      "PENDENT_LAYER": {
                        "config_type": 0
                      }
                    },
                    "is_critical": false,
                    "allow_over_paint": false,
                    "layer_mask": null
                  },
                  "resource": {
                    "res_type": 3,
                    "res_image": {
                      "image_src": {
                        "src_type": 1,
                        "placeholder": 0,
                        "remote": {
                          "url": "https://i1.hdslb.com/bfs/garb/item/20c07ded13498a5b12db99660c766ddd92ecfe31.png",
                          "bfs_style": "widget-layer-avatar"
                        }
                      }
                    }
                  }
                },
                {
                  "layer_id": "",
                  "visible": true,
                  "general_spec": {
                    "pos_spec": {
                      "coordinate_pos": 1,
                      "axis_x": 0.756,
                      "axis_y": 0.772666666666667
                    },
                    "size_spec": {
                      "width": 0.416666666666667,
                      "height": 0.416666666666667
                    },
                    "render_spec": {
                      "opacity": 1
                    }
                  },
                  "layer_config": {
                    "tags": {
                      "GENERAL_CFG": {
                        "config_type": 1,
                        "general_config": {
                          "web_css_style": {
                            "background-color": "rgb(255,255,255)",
                            "border": "2px solid rgba(255,255,255,1)",
                            "borderRadius": "50%",
                            "boxSizing": "border-box"
                          }
                        }
                      },
                      "ICON_LAYER": {
                        "config_type": 0
                      }
                    },
                    "is_critical": false,
                    "allow_over_paint": false,
                    "layer_mask": null
                  },
                  "resource": {
                    "res_type": 3,
                    "res_image": {
                      "image_src": {
                        "src_type": 2,
                        "placeholder": 0,
                        "local": 1
                      }
                    }
                  }
                }
              ],
              "group_mask": null,
              "is_critical_group": true
            },
            "mid": "4168597"
          },
          "face": "https://i1.hdslb.com/bfs/face/6b564631408efc768839b3d0f9065efc63546af2.jpg",
          "face_nft": false,
          "nft_info": null,
          "name": "ZipZipPipe",
          "name_render": null,
          "label": "",
          "mid": 4168597,
          "jump_url": "//space.bilibili.com/4168597/dynamic",
          "following": false,
          "pub_ts": "1797952243",
          "pub_time": "2026年12月22日 23:10",
          "pub_action": "",
          "pub_location_text": "",
          "pendant": {
            "pid": 3399,
            "name": "2233幻星集",
            "image": "https://i1.hdslb.com/bfs/garb/item/20c07ded13498a5b12db99660c766ddd92ecfe31.png",
            "expire": "0",
            "image_enhance": "https://i1.hdslb.com/bfs/garb/item/20c07ded13498a5b12db99660c766ddd92ecfe31.png",
            "image_enhance_frame": "",
            "n_pid": "3399"
          },
          "vip": {
            "type": 2,
            "status": 1,
            "due_date": "1800806400000",
            "vip_pay_type": 0,
            "theme_type": 0,
            "label": {
              "path": "http://i0.hdslb.com/bfs/vip/label_annual.png",
              "text": "年度大会员",
              "label_theme": "annual_vip",
              "text_color": "#FFFFFF",
              "bg_style": 1,
              "bg_color": "#FB7299",
              "border_color": "",
              "use_img_label": true,
              "img_label_uri_hans": "",
              "img_label_uri_hant": "",
              "img_label_uri_hans_static": "https://i0.hdslb.com/bfs/vip/8d4f8bfc713826a5412a0a27eaaac4d6b9ede1d9.png",
              "img_label_uri_hant_static": "https://i0.hdslb.com/bfs/activity-plat/static/20220614/e369244d0b14644f5e1a06431e22a4d5/VEW8fCC0hg.png"
            },
            "avatar_subscript": 1,
            "nickname_color": "#FB7299",
            "role": "3",
            "avatar_subscript_url": "",
            "tv_vip_status": 0,
            "tv_vip_pay_type": 0,
            "tv_due_date": "1612627200",
            "avatar_icon": {
              "icon_type": 1,
              "icon_resource": {
                "type": 0,
                "url": ""
              }
            }
          },
          "official_verify": {
            "type": -1,
            "desc": ""
          },
          "decorate": null,
          "decoration_card": {
            "id": "1719305353002",
            "item_id": "1719305353002",
            "name": "Alice In Cradle 格拉提亚粉丝",
            "card_url": "https://i0.hdslb.com/bfs/garb/620a38402058c6f593b5da1d888b08fef2a5fc24.png",
            "big_card_url": "https://i0.hdslb.com/bfs/garb/620a38402058c6f593b5da1d888b08fef2a5fc24.png",
            "card_type": "2",
            "expire_time": "0",
            "card_type_name": "免费",
            "jump_url": "https://www.bilibili.com/h5/mall/equity-link/collect-home?item_id=1719305353002&isdiy=0&part=card&from=post&f_source=garb&vmid=4168597&native.theme=1&navhide=1",
            "fan": {
              "is_fan": "1",
              "number": "2798",
              "color": "#4C7FFF",
              "name": "Alice In Cradle 格拉提亚",
              "num_desc": "002798",
              "num_prefix": "",
              "color_format": {
                "start_point": "0,0",
                "end_point": "0,100",
                "colors": [
                  "#4C7FFFFF",
                  "#4C7FFFFF"
                ],
                "gradients": [
                  "0",
                  "100"
                ]
              }
            },
            "image_enhance": "https://i0.hdslb.com/bfs/garb/620a38402058c6f593b5da1d888b08fef2a5fc24.png",
            "image_group": null
          },
          "is_top": false,
          "icon_badge": null,
          "views_text": "",
          "official": null,
          "more": null,
          "decorate_card": {
            "id": "1719305353002",
            "item_id": "1719305353002",
            "name": "Alice In Cradle 格拉提亚粉丝",
            "card_url": "https://i0.hdslb.com/bfs/garb/620a38402058c6f593b5da1d888b08fef2a5fc24.png",
            "big_card_url": "https://i0.hdslb.com/bfs/garb/620a38402058c6f593b5da1d888b08fef2a5fc24.png",
            "card_type": "2",
            "expire_time": "0",
            "card_type_name": "免费",
            "jump_url": "https://www.bilibili.com/h5/mall/equity-link/collect-home?item_id=1719305353002&isdiy=0&part=card&from=post&f_source=garb&vmid=4168597&native.theme=1&navhide=1",
            "fan": {
              "is_fan": "1",
              "number": "2798",
              "color": "#4C7FFF",
              "name": "Alice In Cradle 格拉提亚",
              "num_desc": "002798",
              "num_prefix": "",
              "color_format": {
                "start_point": "0,0",
                "end_point": "0,100",
                "colors": [
                  "#4C7FFFFF",
                  "#4C7FFFFF"
                ],
                "gradients": [
                  "0",
                  "100"
                ]
              }
            },
            "image_enhance": "https://i0.hdslb.com/bfs/garb/620a38402058c6f593b5da1d888b08fef2a5fc24.png",
            "image_group": null
          },
          "identity_badges": [],
          "cobuild_badge": null
        },
        "module_more": {
          "rcmd_text": "",
          "three_point_items": [
            {
              "label": "举报",
              "type": "THREE_POINT_REPORT",
              "params": {

              },
              "modal": null,
              "jump_url": ""
            }
          ]
        },
        "module_dispute": null,
        "module_dynamic": {
          "topic": null,
          "desc": null,
          "major": {
            "type": "MAJOR_TYPE_DRAW",
            "none": null,
            "blocked": null,
            "archive": null,
            "pgc": null,
            "courses": null,
            "draw": {
              "items": [
                {
                  "src": "http://i0.hdslb.com/bfs/new_dyn/56a626c110b4fd2cbfefe186fd48092c4168597.png",
                  "width": "1254",
                  "height": "1254",
                  "size": "1616",
                  "live_src": "",
                  "tags": []
                }
              ],
              "id": "419811171"
            },
            "article": null,
            "music": null,
            "common": null,
            "upower_common": null,
            "live": null,
            "live_rcmd": null,
            "medialist": null,
            "subscription": null,
            "ugc_season": null,
            "subscription_new": null,
            "opus": null
          },
          "additional": null
        },
        "module_extend": null,
        "module_stat": {
          "forward": {
            "status": false,
            "count": 23,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "comment": {
            "status": false,
            "count": 1281,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "like": {
            "status": false,
            "count": 1246,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "coin": null,
          "favorite": null
        },
        "module_interaction": null,
        "module_share_info": null,
        "module_fold": null
      },
      "orig": null
    }
  },
  "ttl": 1
}
```

## https://api.bilibili.com/x/polymer/web-dynamic/v1/detail?id=1286495597412483088

```json
{
  "code": 0,
  "message": "0",
  "data": {
    "item": {
      "id_str": "1286495597412483088",
      "type": "DYNAMIC_TYPE_DRAW",
      "basic": {
        "rid_str": "420425781",
        "comment_type": 11,
        "comment_id_str": "420425781",
        "like_icon": {
          "id": "0",
          "start_url": "",
          "action_url": "",
          "end_url": ""
        },
        "in_audit": false,
        "is_only_fans": false,
        "editable": false,
        "open_app_extra": "",
        "jump_url": "",
        "aigc": false
      },
      "visible": true,
      "modules": {
        "module_tag": null,
        "module_author": {
          "type": "AUTHOR_TYPE_NORMAL",
          "avatar": {
            "container_size": {
              "width": 1.35,
              "height": 1.35
            },
            "layers": [],
            "fallback_layers": {
              "group_id": "",
              "layers": [
                {
                  "layer_id": "",
                  "visible": true,
                  "general_spec": {
                    "pos_spec": {
                      "coordinate_pos": 2,
                      "axis_x": 0.675,
                      "axis_y": 0.675
                    },
                    "size_spec": {
                      "width": 1,
                      "height": 1
                    },
                    "render_spec": {
                      "opacity": 1
                    }
                  },
                  "layer_config": {
                    "tags": {
                      "AVATAR_LAYER": {
                        "config_type": 0
                      },
                      "GENERAL_CFG": {
                        "config_type": 1,
                        "general_config": {
                          "web_css_style": {
                            "borderRadius": "50%"
                          }
                        }
                      }
                    },
                    "is_critical": true,
                    "allow_over_paint": false,
                    "layer_mask": null
                  },
                  "resource": {
                    "res_type": 3,
                    "res_image": {
                      "image_src": {
                        "src_type": 1,
                        "placeholder": 6,
                        "remote": {
                          "url": "http://i0.hdslb.com/bfs/face/35ca659c9af1980d272fbc172e6a4f410186654c.jpg",
                          "bfs_style": "widget-layer-avatar"
                        }
                      }
                    }
                  }
                }
              ],
              "group_mask": null,
              "is_critical_group": true
            },
            "mid": "4456176"
          },
          "face": "http://i0.hdslb.com/bfs/face/35ca659c9af1980d272fbc172e6a4f410186654c.jpg",
          "face_nft": false,
          "nft_info": null,
          "name": "上善无形",
          "name_render": null,
          "label": "",
          "mid": 4456176,
          "jump_url": "//space.bilibili.com/4456176/dynamic",
          "following": false,
          "pub_ts": "1798373998",
          "pub_time": "2026年12月27日 20:19",
          "pub_action": "",
          "pub_location_text": "",
          "pendant": {
            "pid": 0,
            "name": "",
            "image": "",
            "expire": "0",
            "image_enhance": "",
            "image_enhance_frame": "",
            "n_pid": "0"
          },
          "vip": {
            "type": 1,
            "status": 0,
            "due_date": "1626451200000",
            "vip_pay_type": 0,
            "theme_type": 0,
            "label": {
              "path": "",
              "text": "",
              "label_theme": "",
              "text_color": "",
              "bg_style": 0,
              "bg_color": "",
              "border_color": "",
              "use_img_label": true,
              "img_label_uri_hans": "",
              "img_label_uri_hant": "",
              "img_label_uri_hans_static": "https://i0.hdslb.com/bfs/vip/d7b702ef65a976b20ed854cbd04cb9e27341bb79.png",
              "img_label_uri_hant_static": "https://i0.hdslb.com/bfs/activity-plat/static/20220614/e369244d0b14644f5e1a06431e22a4d5/KJunwh19T5.png"
            },
            "avatar_subscript": 0,
            "nickname_color": "",
            "role": "0",
            "avatar_subscript_url": "",
            "tv_vip_status": 0,
            "tv_vip_pay_type": 0,
            "tv_due_date": "0",
            "avatar_icon": {
              "icon_type": 0,
              "icon_resource": {
                "type": 0,
                "url": ""
              }
            }
          },
          "official_verify": {
            "type": -1,
            "desc": ""
          },
          "decorate": null,
          "decoration_card": null,
          "is_top": false,
          "icon_badge": null,
          "views_text": "",
          "official": null,
          "more": null,
          "decorate_card": null,
          "identity_badges": [],
          "cobuild_badge": null
        },
        "module_more": {
          "rcmd_text": "",
          "three_point_items": [
            {
              "label": "举报",
              "type": "THREE_POINT_REPORT",
              "params": {

              },
              "modal": null,
              "jump_url": ""
            }
          ]
        },
        "module_dispute": null,
        "module_dynamic": {
          "topic": null,
          "desc": null,
          "major": {
            "type": "MAJOR_TYPE_DRAW",
            "none": null,
            "blocked": null,
            "archive": null,
            "pgc": null,
            "courses": null,
            "draw": {
              "items": [
                {
                  "src": "http://i0.hdslb.com/bfs/new_dyn/ce7e548aca97c83f79e4e2fd57bfc4594456176.png",
                  "width": "1024",
                  "height": "1344",
                  "size": "1237",
                  "live_src": "",
                  "tags": []
                }
              ],
              "id": "420425781"
            },
            "article": null,
            "music": null,
            "common": null,
            "upower_common": null,
            "live": null,
            "live_rcmd": null,
            "medialist": null,
            "subscription": null,
            "ugc_season": null,
            "subscription_new": null,
            "opus": null
          },
          "additional": null
        },
        "module_extend": null,
        "module_stat": {
          "forward": {
            "status": false,
            "count": 16,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "comment": {
            "status": false,
            "count": 533,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "like": {
            "status": false,
            "count": 320,
            "forbidden": false,
            "disabled": false,
            "silent": false,
            "hidden": false
          },
          "coin": null,
          "favorite": null
        },
        "module_interaction": null,
        "module_share_info": null,
        "module_fold": null
      },
      "orig": null
    }
  },
  "ttl": 1
}
```