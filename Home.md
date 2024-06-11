# P-Project-team3
![스크린샷(403)](https://github.com/DaveLee-b/P-project-team3/assets/76063864/c6d36453-c7f4-4d9e-8072-63ce5338ca10)

Data team: + https://github.com/wooing1084/AI_commentary_application_for_sports\

Service Team: + https://github.com/hyoseong-Choi/P-project-team3
+ https://github.com/RyuKwanKon/AI_comentary_front

## **Introduction** - Why This Project?

AI-based broadcasting services have been increasing. Previously, broadcasting services focused on text-based broadcasting or visualizing player information in videos.

### **[Text-Based Broadcasting, Naver Sports]**
Broadcast that outputs important events based on simple text.

<img src="https://github.com/DaveLee-b/P-project-team3/assets/76063864/32bd9e1c-e591-42c9-becc-26fe2e44e2a4"/>

### **[Visualizing Player Info, NBA]**
Track players' status and shot success rates and use it for broadcasting.
<img src="https://github.com/DaveLee-b/P-project-team3/assets/76063864/25549924-9854-4cb5-bbe7-9ff856e8a950"/>

## **Service Architecture** - Overall Service Operation

![Service Architecture](https://github.com/DaveLee-b/P-project-team3/assets/76063864/f33f1ba8-5251-498b-9950-1a85c6c6cbab)

### **Model Server Workflow**

![Model Server Workflow](https://github.com/DaveLee-b/P-project-team3/assets/76063864/72c5653f-4df3-4055-94fc-696f3a2f60f2)

### **Commentary Server Workflow**

1. Save the video analysis information as a JSON file on the server.

![JSON Save](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/00f27a79-a1b4-4e28-b114-1862c7076a1b)

2. When the server starts, read the JSON file to get each object's information, then use the ChatGPT API to generate commentary sentences similar to actual sports broadcasts and save them in the database.

```java
messages.add(new ChatMessage(SYSTEM.value(), "You are a basketball commentator. You're a passionate NBA commentator. I'll give you keywords: team, player name, time after the game started, player's location, and player's actions. With this information, you have to make a commentary within 200 characters. All the players in this game are men. Take this information and make a commentary like you are commentating a real basketball game. Don't put quotation marks in your sentences."));
```
The first message assigns the role and constraints to GPT by setting `ChatMessageRole.SYSTEM`.

```java
messages.add(new ChatMessage(USER.value(), jsonArray.get(j).getAsJsonObject().get("player").getAsString() + ", " +
                        jsonArray.get(j).getAsJsonObject().get("team").getAsString() + ", " + jsonArray.get(j).getAsJsonObject().get("position").getAsString() + ", " +
                        jsonArray.get(j).getAsJsonObject().get("action").getAsString()));
```
The second message includes information from the JSON file necessary for GPT to generate the commentary.

```java
ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
                        .messages(messages)
                        .model("gpt-3.5-turbo-1106")
                        .build();
```
The GPT model is specified as `gpt-3.5-turbo-1106`.

```java
List<ChatCompletionChoice> chatCompletionChoices = openAiService.createChatCompletion(chatCompletionRequest).getChoices();
                for (ChatCompletionChoice completionChoice : chatCompletionChoices) {
                    commentaryRepository.save(Commentary.createCommentary(
                            jsonArray.get(j).getAsJsonObject().get("time").getAsString(), completionChoice.getMessage().getContent()));
                }
```
Send an API request to ChatGPT and save the commentary received in the response along with the time information from the object.

3. When clients request videos and commentaries, provide the original video, the 2D-transformed video, and the commentary.

Original Video
![Original Video](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/b8f4aef0-ed7d-4254-9de1-8b257ac7590f)

2D-Transformed Video
![2D-Transformed Video](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/2a3a1c37-fc6e-41c4-9f18-fdbb4fcb87bb)

Commentary Example
```json
{
    "time": "00:00",
    "content": "And the Nigerian team is off to a strong start with NGR in the corner, making a quick run towards the basket. What a display of speed and agility!"
},
{
    "time": "00:00",
    "content": "And here we have the USA and Nigeria facing off! It's the 3rd quarter and the USA player is making a run near the Nigerian corner. The Nigerian player swiftly intercepts and runs under the USA basketball goal! What a thrilling match!"
},
{
    "time": "00:00",
    "content": "Welcome back basketball fans! We're in the 3rd minute of the game with USA making a run under the Nigerian basketball goal. Oh! Look at that pass from the center of the court by the USA player. The energy on the court is electrifying!"
},
{
    "time": "00:01",
    "content": "And here we have the USA team's center making a quick pass to his teammate, setting up the play early in the game! The communication and teamwork are on display here."
},
{
    "time": "00:01",
    "content": "And the game is underway here in the center court! USA's player makes a quick pass to his teammate, showing some great teamwork early on. But wait, Nigeria intercepts with a pass from the corner! It's a fast-paced start to this match, folks!"
}
```

## **Dependencies**

### Video Model
+ Python == 3.10.12
+ OpenCV == 4.8.0
+ Detectron2
+ Cuda == 11.8
+ Pytorch-Cuda == 2.1.1
+ Numpy == 1.23.5
+ Matplotlib == 3.7.1

### AI Commentary Server
+ SpringBoot == 3.2.0
+ JavaSDK == 17
+ OpenAPI Library == 0.18.2
+ MySQL

### AI Commentary Front
+ React.js == 13.4.0
+ ReactPlayer == 2.13.0
+ Axios == 1.6.2

## **Commentary API** - API Specification
![API Specification](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/2c103cb6-1ef3-4266-963c-c48d423a847b)
| Name                | HTTP Method | API Path                      | Request                                                                                           | Response |
|---------------------|-------------|-------------------------------|---------------------------------------------------------------------------------------------------|----------|
| Create and Save Commentary with GPT | POST        | 52.79.167.196:8080/commentary | time:String(mm:ss), team: String, player: String, position:String, action: String, result: String |
| Provide Commentary | GET         | 52.79.167.196:8080/commentary | List&lt;Commentary&gt;[ { time:Localtime, content: String } ]                                     |
| Stream Video        | GET         | 52.79.167.196:8080/video      | ResponseEntity&lt;ResourceRegion&gt;content-type = "video/mp4"                                    |
| Stream 2D Video     | GET         | 52.79.167.196:8080/2d-video   | ResponseEntity&lt;ResourceRegion&gt;content-type = "video/mp4"                                    |

## **Demo** - Demo Video

[Demo Video Link](https://github.com/RyuKwanKon/AI_comentary_front/assets/97783148/abe54835-68da-4f38-96bb-f900fd0ab01b)