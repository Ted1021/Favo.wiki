# 공식 docs & category
> https://trello.com/b/xdoVhmKj/twitch-developer-platform-roadmap

# 활용방안
> Twitch Platform 으로 부터 제공되는 VOD 와 Stream 서비스를 이용한 컨텐츠 제공
<br>

### 1. public data
- Streaming data 에서 viewer count 를 기준으로 인기 stream 을 가져 올 수 있다.
<br>

### 2. 가져 올 수 있는 데이터 셋
##### 1) User 
> 특정 유저의 페이지나 사용자 개인의 following / follower 상황을 체크 할 수 있고, 기본적인 메타데이터 또한 획득 가능
- ___Page___ (using getUser()) [[Twitch API] getUser](https://dev.twitch.tv/docs/api/reference#get-users)
    - UserID 를 이용해 특정 유저의 페이지 데이터를 받아 올 수 있다.
        - Name, Profile, Description, email, viewCount 등...
<br>

- ___User Following___ (using getUsersFollows()) [[Twitch API] getUsersFollows](https://dev.twitch.tv/docs/api/reference#get-users-follows)
    - 특정 사용자의 following / follower 상태를 받아 올 수 있다.
        - ___to_id___ - 팔로워
        - ___from_id___ - 팔로잉
<br>

##### 2) Video [[Twitch API] getVideo](https://dev.twitch.tv/docs/api/reference#get-videos)
> 다양한 옵션을 통해 비디오를 검색 할 수 있다. _ex)언어, 기간, 정렬(Trending 필드가 있는것이 인상적), 타입_
- ___Meta data___
    - 비디오와 관련된 기본 정보들이 담겨 있다. 하지만, Video URL 이 없어 다른 방식으로 재생을 구현해야 한다.

##### 3) Streaming [[Twitch API] getStream](https://dev.twitch.tv/docs/api/reference#get-streams)
> video 와 같이 정렬 필드는 없지만 기본적으로 viewerCount 를 기준으로 정렬된 결과 값을 보여준다.

### 3. 영상 재생
> Twitch 는 Video 나 Streaming URL 을 제공하고 있지 않기 때문에 별도의 video embedding 로직이 필요하다.
<br>

[[WebView 활용]](https://stackoverflow.com/questions/30313933/playing-twitch-tv-video-within-android-app-android-studio-development) 
<br>

[[Twitch Embedding Docs]](https://dev.twitch.tv/docs/embed#non-interactive-inline-frames-for-live-streams-and-vods)
<br>
 