## Data Structure

![Diagram_finish2](https://user-images.githubusercontent.com/54785805/69021369-e8c63800-09fa-11ea-8307-624cff50b369.png)

* JSON 예시

* Model
```json 
   {   
        "_type":"org.uengine.model.DomainModel",
        "boundedContexts":[
           { 
             "_type":"org.uengine.model.BoundedContext",
             "name":"order",
             "aggregates":[] 
           }
         ]
   }
```

* BoundedContext
```json 

   {
      "_type": "org.uengine.model.BoundedContext",
      "name": "order",
      "aggregates": [],
      "ports": 8081
    }
```

* Aggregate
```json 
    {
          "_type": "org.uengine.model.Aggregate",
          "name": "Order",
          "aggregateRoot": {
            "_type": "org.uengine.model.ClassDefinition",
            "fieldDescriptors": [
              {
                "_type": "org.uengine.model.FieldDescriptor",
                "name": "id",
                "className": "Long",
                "isKey": true
              }
            ]
          },
          "events": [],
          "commands": [],
          "policies": [],
       
    }
```

* Event
```json 
    {
          "_type": "org.uengine.model.Event",
          "name": "ordered",
          "aggregateName": "Order",
          "fieldDescriptors": [
               {
                  "_type": "org.uengine.model.FieldDescriptor",
                  "name": "id",
                  "className": "Long",
                  "isKey": true
                }
            ],
           "eventToPolicy": "Pub/Sub",
           "trigger": "@PrePersist",
     }
```

* Command
```json 
     {
            "_type": "org.uengine.model.Command",
            "name": "order",
            "aggregateName": "Order",
            "restfulType": "GET",
            "fieldDescriptors": [
               {
                 "_type": "org.uengine.model.FieldDescriptor",
                 "name": "id",
                 "className": "Long",
                 "isKey": true
               }
             ]
      }
```

* Policy
```json 
      {
           "_type": "org.uengine.model.Policy",
           "name": "OrderReceived",
           "aggregateName": "Delivery",
           "eventToPolicy": "Pub/Sub",
           "relationEventInfo": 
             {
                "_type": "org.uengine.model.Event",
                "name": "evnet",
                "namePascalCase": "Evnet",
                "aggregateName": "Order",
                "fieldDescriptors": [
                    {
                      "_type": "org.uengine.model.FieldDescriptor",
                      "name": "id",
                      "className": "Long",
                      "isKey": true
                    }
                 ]
              }
      }
```

# Templates 구조
```
# templates폴더 -> 'spring-boot' 형식의 Template구조 생성

 * Templates 폴더에 있는 'spring-boot' 폴더 구조에 따라 Template 생성
```
![image](https://user-images.githubusercontent.com/54785805/68923486-cb5a5980-07c1-11ea-8dca-44833309f927.png)  
  
  
  
# Template 및 Data Mapping 
```
# Data 와 Template mapping 를 템플릿 엔진을 이용하여 구현

 * BoundedContext(최상위 폴더) -> 기본 파일 생성
 * Aggregate -> Controll ,EventListner, Entity, Repository
 * Event -> Event 구현
 * Command -> Controll 함수 구현 
 * Policy -> EventListner, Aggregate(Entity) 함수 구현
```
![image](https://user-images.githubusercontent.com/54785805/68923947-ee393d80-07c2-11ea-9fd4-665ec2a8b072.png)

