# Data Structure
* EventStorming 객체의 전체적인 구조는 아래의 ClassDiagram과 같다.

![image](https://user-images.githubusercontent.com/54785805/69495454-97420f80-0f0a-11ea-9f0f-41037a79eb62.png)

# Example EventStorming

![image](https://user-images.githubusercontent.com/16382067/69516173-3c54fa80-0f94-11ea-8e23-fecfe770c0ee.png)

# Example Json
### 상단의 EventStorming을 Json 객체로 전환하면 아래와 같다.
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

# 구조 설명

## Model

* Bounded Context들을 가지는 최상위 객체이며, 선택된 template의 for-model 내부의 Template들을 1회 생성한다.

```json
{
  "_type": "org.uengine.model.DomainModel",
  "boundedContexts": [
    { ... }
  ]
}
```

## Bounded Context

* Aggregate들을 가지는 객체이며, 선택된 template들을 Project 별로 생성한다. (for-model 폴더 제외)
ex) pom.xml, Applicaiton.java 등...
```JSON
{
  "_type": "org.uengine.model.BoundedContext",
  "name": "Order",
  "aggregates": [],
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
}
```

## Aggregate
* Aggregate는 Event, Command, Policy를 가지는 객체이며 Aggregate안에 속해있는 Event, Command, Policy를 통하여 파일을 생성한다.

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

## Event
* Event를 발행하는 객체
```json
{
  "description_text": "도메인 전문가가 정의함. \n이벤트 퍼블리싱",
  "_type": "org.uengine.model.Event",
  "name": "OrderPlaced",
  "namePascalCase": "OrderPlaced",
  "nameCamelCase": "orderPlaced",
  "aggregate": {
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
```


## Command
* API에 관련된 행위를 결정하는 객체
```json
{
  "description_text": "행동, 결정 등의 값들에 대한 정의\n(UI 혹은 API)",
  "_type": "org.uengine.model.Command",
  "name": "order",
  "namePascalCase": "Order",
  "nameCamelCase": "order",
  "aggregate": { ... },
  "aggregateId": "1dcac902-313e-ce93-2c0d-eff61e64b67f",
  "boundedContext": "Order",
  "restfulType": "POST",
  "elementView": {
    "_type": "org.uengine.model.Command",
    "id": "dde77ae5-44f3-39e6-ad74-ef8c09870413",
    "x": 429,
    "y": 391,
    "width": 100,
    "height": 100,
    "style": "{}",
    "z-index": 999
  },
  "checkValue": false,
  "drawer": false,
  "selected": true,
  "editing": false,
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
```

## Policy
* Event를 수신하는 객체
```json
{
  "description_text": "업무정책\n이벤트에 대한 반응 (subscribe)\n",
  "_type": "org.uengine.model.Policy",
  "name": "ChangeInventory",
  "namePascalCase": "ChangeInventory",
  "aggregate": { ... },
  "aggregateId": "a67f79c8-c1df-16e7-cb0f-dbd566efaa5e",
  "boundedContext": "Product",
  "elementView": {},
  "checkValue": false,
  "drawer": false,
  "selected": false,
  "editing": false,
  "eventToPolicy": "Pub/Sub",
  "relationEventInfo": {},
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

```

# Template 작성 방법


# Template 생성관련 영상
[![Youtube](http://img.youtube.com/vi/SGlCX_1-PCI/0.jpg)](https://youtu.be/SGlCX_1-PCI)
