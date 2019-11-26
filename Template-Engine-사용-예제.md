# Template 생성관련 영상
* Example) Hello-World   
[![Youtube](http://img.youtube.com/vi/SGlCX_1-PCI/0.jpg)](https://youtu.be/SGlCX_1-PCI)

# Template 예제 설명
## 1. 사용할 데이터
<details>
<summary>EventStorming to JSON Example Open/Close</summary>

```json
{
  "_type": "org.uengine.model.DomainModel",
  "boundedContexts": [
    {
      "_type": "org.uengine.model.BoundedContext",
      "name": "Order",
      "aggregates": [
        {
          "_type": "org.uengine.model.Aggregate",
          "name": "Order",
          "namePascalCase": "Order",
          "nameCamelCase": "order",
          "elementView": {
            "_type": "org.uengine.model.Aggregate",
            "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
            "x": 503,
            "y": 491,
            "width": 100,
            "height": 100,
            "style": "{}"
          },
          "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
          "checkValue": false,
          "drawer": false,
          "selected": false,
          "boundedContext": "Order",
          "aggregateRoot": {
            "_type": "org.uengine.model.ClassDefinition",
            "fieldDescriptors": [
              {
                "_type": "org.uengine.model.FieldDescriptor",
                "name": "id",
                "className": "Long",
                "nameCamelCase": "id",
                "namePascalCase": "Id",
                "isKey": true
              }
            ],
            "keyFieldDescriptor": {
              "_type": "org.uengine.model.FieldDescriptor",
              "name": "id",
              "className": "Long",
              "nameCamelCase": "id",
              "namePascalCase": "Id",
              "isKey": true
            }
          },
          "events": [
            {
              "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
              "_type": "org.uengine.model.Event",
              "name": "OrderPlaced",
              "namePascalCase": "OrderPlaced",
              "nameCamelCase": "orderPlaced",
              "aggregate": {
                "_type": "org.uengine.model.Aggregate",
                "name": "Order",
                "namePascalCase": "Order",
                "nameCamelCase": "order",
                "elementView": {
                  "_type": "org.uengine.model.Aggregate",
                  "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                  "x": 503,
                  "y": 491,
                  "width": 100,
                  "height": 100,
                  "style": "{}"
                },
                "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                "checkValue": true,
                "drawer": false,
                "selected": false,
                "boundedContext": "BoundedContext529",
                "aggregateRoot": {
                  "_type": "org.uengine.model.ClassDefinition",
                  "fieldDescriptors": [
                    {
                      "_type": "org.uengine.model.FieldDescriptor",
                      "name": "id",
                      "className": "Long",
                      "nameCamelCase": "id",
                      "namePascalCase": "Id",
                      "isKey": true
                    }
                  ]
                },
                "events": [
                  {
                    "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
                    "_type": "org.uengine.model.Event",
                    "name": "Buy",
                    "namePascalCase": "Buy",
                    "nameCamelCase": "buy",
                    "aggregate": {
                      "_type": "org.uengine.model.Aggregate",
                      "name": "Agg",
                      "namePascalCase": "Agg",
                      "nameCamelCase": "agg",
                      "elementView": {
                        "_type": "org.uengine.model.Aggregate",
                        "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                        "x": 503,
                        "y": 487,
                        "width": 100,
                        "height": 100,
                        "style": "{}"
                      },
                      "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                      "checkValue": false,
                      "drawer": false,
                      "selected": false,
                      "boundedContext": "BoundedContext529",
                      "aggregateRoot": {
                        "_type": "org.uengine.model.ClassDefinition",
                        "fieldDescriptors": [
                          {
                            "_type": "org.uengine.model.FieldDescriptor",
                            "name": "id",
                            "className": "Long",
                            "nameCamelCase": "id",
                            "namePascalCase": "Id",
                            "isKey": true
                          }
                        ]
                      },
                      "events": [],
                      "commands": [],
                      "policies": []
                    },
                    "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                    "boundedContext": "BoundedContext529",
                    "fieldDescriptors": [
                      {
                        "_type": "org.uengine.model.FieldDescriptor",
                        "name": "id",
                        "className": "Long",
                        "nameCamelCase": "id",
                        "namePascalCase": "Id",
                        "isKey": true
                      }
                    ],
                    "elementView": {
                      "_type": "org.uengine.model.Event",
                      "id": "6a33f52b-299e-8d32-8cac-b0e2656cbc5d",
                      "x": 604,
                      "y": 391,
                      "width": 100,
                      "height": 100,
                      "style": "{}",
                      "angle": 0
                    },
                    "checkValue": false,
                    "drawer": false,
                    "selected": false,
                    "editing": false,
                    "eventToPolicy": "Pub/Sub",
                    "trigger": "@PrePersist"
                  }
                ],
                "commands": [],
                "policies": []
              },
              "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
              "boundedContext": "Order",
              "fieldDescriptors": [
                {
                  "_type": "org.uengine.model.FieldDescriptor",
                  "name": "id",
                  "className": "Long",
                  "nameCamelCase": "id",
                  "namePascalCase": "Id",
                  "isKey": true
                }
              ],
              "elementView": {
                "_type": "org.uengine.model.Event",
                "id": "6a33f52b-299e-8d32-8cac-b0e2656cbc5d",
                "x": 604,
                "y": 391,
                "width": 100,
                "height": 100,
                "style": "{}",
                "angle": 0
              },
              "checkValue": false,
              "drawer": false,
              "selected": false,
              "editing": false,
              "eventToPolicy": "Pub/Sub",
              "trigger": "@PrePersist",
              "options": {
                "package": "com.test",
                "packagePath": "src/main/java/com/test"
              }
            }
          ],
          "commands": [],
          "policies": [],
          "options": {
            "package": "com.test",
            "packagePath": "src/main/java/com/test"
          }
        }
      ],
      "elementView": {
        "_type": "org.uengine.model.BoundedContext",
        "id": "a2afe892-a01a-6187-7d37-991ca27ca9a1",
        "x": 529,
        "y": 442,
        "width": 300,
        "height": 300,
        "style": "{}"
      },
      "drawer": false,
      "checkValue": false,
      "selected": false,
      "portGenerated": 8081,
      "options": {
        "package": "com.test",
        "packagePath": "src/main/java/com/test"
      }
    },
    {
      "_type": "org.uengine.model.BoundedContext",
      "name": "Product",
      "aggregates": [
        {
          "_type": "org.uengine.model.Aggregate",
          "name": "Product",
          "namePascalCase": "Product",
          "nameCamelCase": "product",
          "elementView": {
            "_type": "org.uengine.model.Aggregate",
            "id": "a67f79c8-c1df-16e7-cb0f-dbd566efaa5e",
            "x": 1071,
            "y": 486,
            "width": 100,
            "height": 100,
            "style": "{}"
          },
          "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
          "checkValue": false,
          "drawer": false,
          "selected": false,
          "boundedContext": "Product",
          "aggregateRoot": {
            "_type": "org.uengine.model.ClassDefinition",
            "fieldDescriptors": [
              {
                "_type": "org.uengine.model.FieldDescriptor",
                "name": "id",
                "className": "Long",
                "nameCamelCase": "id",
                "namePascalCase": "Id",
                "isKey": true
              }
            ],
            "keyFieldDescriptor": {
              "_type": "org.uengine.model.FieldDescriptor",
              "name": "id",
              "className": "Long",
              "nameCamelCase": "id",
              "namePascalCase": "Id",
              "isKey": true
            }
          },
          "events": [],
          "commands": [],
          "policies": [
            {
              "description_text": "업무정책\n이벤트에 대한 반응 (subscribe)\n",
              "_type": "org.uengine.model.Policy",
              "name": "ChangeInventory",
              "namePascalCase": "ChangeInventory",
              "aggregate": {
                "_type": "org.uengine.model.Aggregate",
                "name": "Product",
                "namePascalCase": "Product",
                "nameCamelCase": "product",
                "elementView": {
                  "_type": "org.uengine.model.Aggregate",
                  "id": "a67f79c8-c1df-16e7-cb0f-dbd566efaa5e",
                  "x": 1071,
                  "y": 486,
                  "width": 100,
                  "height": 100,
                  "style": "{}"
                },
                "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                "checkValue": true,
                "drawer": false,
                "selected": false,
                "boundedContext": "BoundedContext1111",
                "aggregateRoot": {
                  "_type": "org.uengine.model.ClassDefinition",
                  "fieldDescriptors": [
                    {
                      "_type": "org.uengine.model.FieldDescriptor",
                      "name": "id",
                      "className": "Long",
                      "nameCamelCase": "id",
                      "namePascalCase": "Id",
                      "isKey": true
                    }
                  ]
                },
                "events": [],
                "commands": [],
                "policies": [
                  {
                    "description_text": "업무정책\n이벤트에 대한 반응 (subscribe)\n",
                    "_type": "org.uengine.model.Policy",
                    "name": "order",
                    "namePascalCase": "Order",
                    "aggregate": {
                      "_type": "org.uengine.model.Aggregate",
                      "name": "Agg2",
                      "namePascalCase": "Agg2",
                      "nameCamelCase": "agg2",
                      "elementView": {
                        "_type": "org.uengine.model.Aggregate",
                        "id": "a67f79c8-c1df-16e7-cb0f-dbd566efaa5e",
                        "x": 1131,
                        "y": 486,
                        "width": 100,
                        "height": 100,
                        "style": "{}"
                      },
                      "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                      "checkValue": false,
                      "drawer": false,
                      "selected": false,
                      "boundedContext": "BoundedContext1111",
                      "aggregateRoot": {
                        "_type": "org.uengine.model.ClassDefinition",
                        "fieldDescriptors": [
                          {
                            "_type": "org.uengine.model.FieldDescriptor",
                            "name": "id",
                            "className": "Long",
                            "nameCamelCase": "id",
                            "namePascalCase": "Id",
                            "isKey": true
                          }
                        ]
                      },
                      "events": [],
                      "commands": [],
                      "policies": []
                    },
                    "aggregateId": "a67f79c8-c1df-16e7-cb0f-dbd566efaa5e",
                    "boundedContext": "BoundedContext1111",
                    "elementView": {
                      "_type": "org.uengine.model.Policy",
                      "id": "3a62dd19-7e95-4101-5143-5cb7cf6bd454",
                      "x": 971,
                      "y": 387,
                      "width": 100,
                      "height": 100,
                      "style": "{}"
                    },
                    "checkValue": false,
                    "drawer": false,
                    "selected": false,
                    "editing": false,
                    "eventToPolicy": "Pub/Sub",
                    "relationEventInfo": {
                      "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
                      "_type": "org.uengine.model.Event",
                      "name": "OrderPlaced",
                      "namePascalCase": "OrderPlaced",
                      "nameCamelCase": "orderPlaced",
                      "aggregate": {
                        "_type": "org.uengine.model.Aggregate",
                        "name": "Order",
                        "namePascalCase": "Order",
                        "nameCamelCase": "order",
                        "elementView": {
                          "_type": "org.uengine.model.Aggregate",
                          "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                          "x": 503,
                          "y": 491,
                          "width": 100,
                          "height": 100,
                          "style": "{}"
                        },
                        "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                        "checkValue": true,
                        "drawer": false,
                        "selected": false,
                        "boundedContext": "BoundedContext529",
                        "aggregateRoot": {
                          "_type": "org.uengine.model.ClassDefinition",
                          "fieldDescriptors": [
                            {
                              "_type": "org.uengine.model.FieldDescriptor",
                              "name": "id",
                              "className": "Long",
                              "nameCamelCase": "id",
                              "namePascalCase": "Id",
                              "isKey": true
                            }
                          ]
                        },
                        "events": [
                          {
                            "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
                            "_type": "org.uengine.model.Event",
                            "name": "Buy",
                            "namePascalCase": "Buy",
                            "nameCamelCase": "buy",
                            "aggregate": {
                              "_type": "org.uengine.model.Aggregate",
                              "name": "Agg",
                              "namePascalCase": "Agg",
                              "nameCamelCase": "agg",
                              "elementView": {
                                "_type": "org.uengine.model.Aggregate",
                                "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                                "x": 503,
                                "y": 487,
                                "width": 100,
                                "height": 100,
                                "style": "{}"
                              },
                              "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                              "checkValue": false,
                              "drawer": false,
                              "selected": false,
                              "boundedContext": "BoundedContext529",
                              "aggregateRoot": {
                                "_type": "org.uengine.model.ClassDefinition",
                                "fieldDescriptors": [
                                  {
                                    "_type": "org.uengine.model.FieldDescriptor",
                                    "name": "id",
                                    "className": "Long",
                                    "nameCamelCase": "id",
                                    "namePascalCase": "Id",
                                    "isKey": true
                                  }
                                ]
                              },
                              "events": [],
                              "commands": [],
                              "policies": []
                            },
                            "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                            "boundedContext": "BoundedContext529",
                            "fieldDescriptors": [
                              {
                                "_type": "org.uengine.model.FieldDescriptor",
                                "name": "id",
                                "className": "Long",
                                "nameCamelCase": "id",
                                "namePascalCase": "Id",
                                "isKey": true
                              }
                            ],
                            "elementView": {
                              "_type": "org.uengine.model.Event",
                              "id": "6a33f52b-299e-8d32-8cac-b0e2656cbc5d",
                              "x": 604,
                              "y": 391,
                              "width": 100,
                              "height": 100,
                              "style": "{}",
                              "angle": 0
                            },
                            "checkValue": false,
                            "drawer": false,
                            "selected": false,
                            "editing": false,
                            "eventToPolicy": "Pub/Sub",
                            "trigger": "@PrePersist"
                          }
                        ],
                        "commands": [],
                        "policies": []
                      },
                      "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                      "boundedContext": "BoundedContext529",
                      "fieldDescriptors": [
                        {
                          "_type": "org.uengine.model.FieldDescriptor",
                          "name": "id",
                          "className": "Long",
                          "nameCamelCase": "id",
                          "namePascalCase": "Id",
                          "isKey": true
                        }
                      ],
                      "elementView": {
                        "_type": "org.uengine.model.Event",
                        "id": "6a33f52b-299e-8d32-8cac-b0e2656cbc5d",
                        "x": 604,
                        "y": 391,
                        "width": 100,
                        "height": 100,
                        "style": "{}",
                        "angle": 0
                      },
                      "checkValue": false,
                      "drawer": false,
                      "selected": false,
                      "editing": false,
                      "eventToPolicy": "Pub/Sub",
                      "trigger": "@PrePersist"
                    },
                    "nameCamelCase": "order",
                    "fieldDescriptors": [
                      {
                        "_type": "org.uengine.model.FieldDescriptor",
                        "name": "id",
                        "className": "Long",
                        "nameCamelCase": "id",
                        "namePascalCase": "Id",
                        "isKey": true
                      }
                    ]
                  }
                ]
              },
              "aggregateId": "a67f79c8-c1df-16e7-cb0f-dbd566efaa5e",
              "boundedContext": "Product",
              "elementView": {
                "_type": "org.uengine.model.Policy",
                "id": "3a62dd19-7e95-4101-5143-5cb7cf6bd454",
                "x": 985,
                "y": 391,
                "width": 128,
                "height": 100,
                "style": "{}"
              },
              "checkValue": false,
              "drawer": false,
              "selected": false,
              "editing": false,
              "eventToPolicy": "Pub/Sub",
              "relationEventInfo": {
                "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
                "_type": "org.uengine.model.Event",
                "name": "OrderPlaced",
                "namePascalCase": "OrderPlaced",
                "nameCamelCase": "orderPlaced",
                "aggregate": {
                  "_type": "org.uengine.model.Aggregate",
                  "name": "Order",
                  "namePascalCase": "Order",
                  "nameCamelCase": "order",
                  "elementView": {
                    "_type": "org.uengine.model.Aggregate",
                    "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                    "x": 503,
                    "y": 491,
                    "width": 100,
                    "height": 100,
                    "style": "{}"
                  },
                  "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                  "checkValue": true,
                  "drawer": false,
                  "selected": false,
                  "boundedContext": "BoundedContext529",
                  "aggregateRoot": {
                    "_type": "org.uengine.model.ClassDefinition",
                    "fieldDescriptors": [
                      {
                        "_type": "org.uengine.model.FieldDescriptor",
                        "name": "id",
                        "className": "Long",
                        "nameCamelCase": "id",
                        "namePascalCase": "Id",
                        "isKey": true
                      }
                    ]
                  },
                  "events": [
                    {
                      "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
                      "_type": "org.uengine.model.Event",
                      "name": "Buy",
                      "namePascalCase": "Buy",
                      "nameCamelCase": "buy",
                      "aggregate": {
                        "_type": "org.uengine.model.Aggregate",
                        "name": "Agg",
                        "namePascalCase": "Agg",
                        "nameCamelCase": "agg",
                        "elementView": {
                          "_type": "org.uengine.model.Aggregate",
                          "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                          "x": 503,
                          "y": 487,
                          "width": 100,
                          "height": 100,
                          "style": "{}"
                        },
                        "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
                        "checkValue": false,
                        "drawer": false,
                        "selected": false,
                        "boundedContext": "BoundedContext529",
                        "aggregateRoot": {
                          "_type": "org.uengine.model.ClassDefinition",
                          "fieldDescriptors": [
                            {
                              "_type": "org.uengine.model.FieldDescriptor",
                              "name": "id",
                              "className": "Long",
                              "nameCamelCase": "id",
                              "namePascalCase": "Id",
                              "isKey": true
                            }
                          ]
                        },
                        "events": [],
                        "commands": [],
                        "policies": []
                      },
                      "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                      "boundedContext": "BoundedContext529",
                      "fieldDescriptors": [
                        {
                          "_type": "org.uengine.model.FieldDescriptor",
                          "name": "id",
                          "className": "Long",
                          "nameCamelCase": "id",
                          "namePascalCase": "Id",
                          "isKey": true
                        }
                      ],
                      "elementView": {
                        "_type": "org.uengine.model.Event",
                        "id": "6a33f52b-299e-8d32-8cac-b0e2656cbc5d",
                        "x": 604,
                        "y": 391,
                        "width": 100,
                        "height": 100,
                        "style": "{}",
                        "angle": 0
                      },
                      "checkValue": false,
                      "drawer": false,
                      "selected": false,
                      "editing": false,
                      "eventToPolicy": "Pub/Sub",
                      "trigger": "@PrePersist"
                    }
                  ],
                  "commands": [],
                  "policies": []
                },
                "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
                "boundedContext": "Order",
                "fieldDescriptors": [
                  {
                    "_type": "org.uengine.model.FieldDescriptor",
                    "name": "id",
                    "className": "Long",
                    "nameCamelCase": "id",
                    "namePascalCase": "Id",
                    "isKey": true
                  }
                ],
                "elementView": {
                  "_type": "org.uengine.model.Event",
                  "id": "6a33f52b-299e-8d32-8cac-b0e2656cbc5d",
                  "x": 604,
                  "y": 391,
                  "width": 100,
                  "height": 100,
                  "style": "{}",
                  "angle": 0
                },
                "checkValue": false,
                "drawer": false,
                "selected": false,
                "editing": false,
                "eventToPolicy": "Pub/Sub",
                "trigger": "@PrePersist",
                "options": {
                  "package": "com.test",
                  "packagePath": "src/main/java/com/test"
                }
              },
              "nameCamelCase": "changeInventory",
              "fieldDescriptors": [
                {
                  "_type": "org.uengine.model.FieldDescriptor",
                  "name": "id",
                  "className": "Long",
                  "nameCamelCase": "id",
                  "namePascalCase": "Id",
                  "isKey": true
                }
              ],
              "options": {
                "package": "com.test",
                "packagePath": "src/main/java/com/test"
              }
            }
          ],
          "options": {
            "package": "com.test",
            "packagePath": "src/main/java/com/test"
          }
        }
      ],
      "elementView": {
        "_type": "org.uengine.model.BoundedContext",
        "id": "0bb6b1a5-b14c-8f8b-9923-dbc9e52581e0",
        "x": 1051,
        "y": 442,
        "width": 300,
        "height": 300,
        "style": "{}"
      },
      "drawer": false,
      "checkValue": false,
      "selected": false,
      "portGenerated": 8082,
      "options": {
        "package": "com.test",
        "packagePath": "src/main/java/com/test"
      }
    }
  ]
}
```
</details>

## 2. Template 작성방법
### Spring-boot Example (Entity.java)
1. {{ Mustache }} 를 사용하며, Mustache는 {{ }} 안의 값을 json key로 value값을 받아온다.
2. 우선 생성할 파일의 최상단은 아래와 같은 구조의 3개의 key, value로 구성되어 있다.
* example
```yaml
forEach: Aggregate
fileName: {{namePascalCase}}.java
path: {{boundedContext}}/{{{options.packagePath}}}
---
```
3. 우선 각 key의 의미는 아래와 같다.
```yaml
forEach: # 어떠한 단위로 생성이 될 파일인지.
fileName: # 파일명이 어떻게 작성 될 것인지.
path: # 파일의 위치가 어떻게 될 것인지 작성.
---
```
4. 따라서 1. 의 예제를 풀어 쓰자면 아래와 같다.
```yaml
forEach: Aggregate # Aggregate 단위로 해당 변수값을  생성됨.
fileName: {{namePascalCase}}.java  # Aggregate의 {{namePascalCase}}(변수명).java 라는 파일명으로 생성됨.
path: {{boundedContext}}/{{{options.packagePath}}}  # Aggregate가 boundedContext밑의 {{{options.packagePath}}} 밑에 생성됨.

# "options": {
#        "package": "com.test", -> ProjectName
#        "packagePath": "src/main/java/com/test" -> 기본 Java 구조 src/main/java + projectName
#      }
---
```
5. 이제 하단의 Source Code를 작성하여 준다. Aggregate의 변수들을 이용하여 구성하면 된다. 
#### 이용한 Aggregate의 값과, Aggregate의 변수를 이용한 Entity.java의 결과는 아래와 같다.

* Aggregate JSON
```json
{
  "_type": "org.uengine.model.Aggregate",
  "name": "Order",
  "namePascalCase": "Order",
  "nameCamelCase": "order",
  "elementView": {
    "_type": "org.uengine.model.Aggregate",
    "id": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
    "x": 503,
    "y": 491,
    "width": 100,
    "height": 100,
    "style": "{}"
  },
  "description_text": "비즈니스 로직 처리의 도메인 객체 덩어리\n(서로 연결된 하나 이상의 엔터티 및 value objects의 집합체)",
  "checkValue": false,
  "drawer": false,
  "selected": false,
  "boundedContext": "Order",
  "aggregateRoot": {
    "_type": "org.uengine.model.ClassDefinition",
    "fieldDescriptors": [
      {
        "_type": "org.uengine.model.FieldDescriptor",
        "name": "id",
        "className": "Long",
        "nameCamelCase": "id",
        "namePascalCase": "Id",
        "isKey": true
      }
    ],
    "keyFieldDescriptor": {
      "_type": "org.uengine.model.FieldDescriptor",
      "name": "id",
      "className": "Long",
      "nameCamelCase": "id",
      "namePascalCase": "Id",
      "isKey": true
    }
  },
  "events": [ ... ],
  "commands": [ ... ],
  "policies": [ ... ],
  "options": {
    "package": "com.test",
    "packagePath": "src/main/java/com/test"
  }
}
```

* Entity.java
```Java
package {{options.package}};

import javax.persistence.*;
import java.util.List;

@Entity
@Table(name="{{namePascalCase}}table")
public class {{namePascalCase}} {

    {{#aggregateRoot.fieldDescriptors}}
    {{#isKey}}
    @Id
    @GeneratedValue(strategy=GenerationType.AUTO)
    {{/isKey}}
    private {{className}} {{nameCamelCase}};
    {{/aggregateRoot.fieldDescriptors}}

    {{#aggregateRoot.fieldDescriptors}}
    public {{className}} get{{namePascalCase}}() {
        return {{nameCamelCase}};
    }

    public void set{{namePascalCase}}({{className}} {{nameCamelCase}}) {
        this.{{nameCamelCase}} = {{nameCamelCase}};
    }
    {{/aggregateRoot.fieldDescriptors}}


{{#events}}
    {{trigger}}
    public void publish{{namePascalCase}}(@Payload String message,ConsumerRecord<?, ?> consumerRecord)
        {
            System.out.println("##### listener : "+message);
            ObjectMapper objectMapper=new ObjectMapper();
            objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,false);

            {{namePascalCase}} {{nameCamelCase}} = null;

            try{
                {{nameCamelCase}}=objectMapper.readValue( message,{{namePascalCase}}.class );
                System.out.println(" #### type = "+{{name}}.getEventType());

                if( {{nameCamelCase}}.getEventType()!=null &&
                    {{nameCamelCase}}.getEventType().equals( {{namePascalCase}}.class.getSimpleName()) )
                    {
                        // TO-DO :: Implement your Logic here.
                    }
                }catch(Exception e){

             }
        }
{{/events}}

}
```

6. 위에서 작성된 값 2번과 5번의 Entity.java를 합치면 아래와 같다.
```Java
forEach: Aggregate
fileName: {{namePascalCase}}.java
path: {{boundedContext}}/{{{options.packagePath}}}
---
package {{options.package}};

import javax.persistence.*;
import java.util.List;

@Entity
@Table(name="{{namePascalCase}}table")
public class {{namePascalCase}} {

    {{#aggregateRoot.fieldDescriptors}}
    {{#isKey}}
    @Id
    @GeneratedValue(strategy=GenerationType.AUTO)
    {{/isKey}}
    private {{className}} {{nameCamelCase}};
    {{/aggregateRoot.fieldDescriptors}}

    {{#aggregateRoot.fieldDescriptors}}
    public {{className}} get{{namePascalCase}}() {
        return {{nameCamelCase}};
    }

    public void set{{namePascalCase}}({{className}} {{nameCamelCase}}) {
        this.{{nameCamelCase}} = {{nameCamelCase}};
    }
    {{/aggregateRoot.fieldDescriptors}}


{{#events}}
    {{trigger}}
    public void publish{{namePascalCase}}(@Payload String message,ConsumerRecord<?, ?> consumerRecord)
        {
            System.out.println("##### listener : "+message);
            ObjectMapper objectMapper=new ObjectMapper();
            objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES,false);

            {{namePascalCase}} {{nameCamelCase}} = null;

            try{
                {{nameCamelCase}}=objectMapper.readValue( message,{{namePascalCase}}.class );
                System.out.println(" #### type = "+{{name}}.getEventType());

                if( {{nameCamelCase}}.getEventType()!=null &&
                    {{nameCamelCase}}.getEventType().equals( {{namePascalCase}}.class.getSimpleName()) )
                    {
                        // TO-DO :: Implement your Logic here.
                    }
                }catch(Exception e){

             }
        }
{{/events}}

}
```

7. Aggregate와, Entity.java를 Mustache를 사용하여 변환하면 아래와 같은 결과물이 나온다.
```Java
package com.test;

import javax.persistence.*;
import java.util.List;

@Entity
@Table(name = "Ordertable")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    @PrePersist
    public void publishOrderPlaced(@Payload String message, ConsumerRecord<?, ?> consumerRecord) {
        System.out.println("##### listener : " + message);
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        OrderPlaced orderPlaced = null;
        try {
            orderPlaced = objectMapper.readValue(message, OrderPlaced.class);
            System.out.println(" #### type = " + OrderPlaced.getEventType());
            if (orderPlaced.getEventType() != null && orderPlaced.getEventType().equals(OrderPlaced.class.getSimpleName())) {
                // TO-DO :: Implement your Logic here.
            }

        } catch (Exception e) {

        }
    }
}


```

