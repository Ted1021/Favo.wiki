# 1. 정의
- Youtube 내의 컨텐츠들에 대한 다양한 정보를 얻을 수 있는 OpenAPI
<br>

# 2. 제공기능
- 사용자의 구독목록, 재생목록 뿐만아니라 여러 동영상, 채널등의 검색기능 또한 제공하고 있다.
- 다음의 링크에서 제공하는 기능들을 확인 할 수 있다.
[Youtube Data API Reference](https://developers.google.com/youtube/v3/docs/)
<br>

# 3. 활용방법
- 사용자와 관련된 대부분의 서비스는 OAuth 인증이 필요하기 때문에 정확한 권한설정과 AccessToken의 관리가 중요하다.
- API 문서에 나와있는 Code Sample 이 빈번하게 사용되는 Google OAuth 권한 신청의 형태가 아니었기 때문에 익숙한 형태로 변경하는 작업이 필요했다.

### 1) ___API Console___ 에 App 등록
> 다음의 링크의 안내를 따라 App 을 등록한다.
[Set Application](https://developers.google.com/youtube/registering_an_application)
<br>

### 2) ___GoogleSignInOptions___ 를 이용해 사용자에게 OAuth 권한 신청
> 사용자의 Google 계정을 선택하고, ___scope___ API 사용에 필요한 권한을 신청 할 수 있다. 궁극적으로 Google Credential 에 필요한 _Account_ 를 획득하는 것이 목표이다.
<br>

```
GoogleSignInOptions gso = new GoogleSignInOptions
.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
.requestIdToken(getString(R.string.google_client_id))
.requestScopes(new Scope(YouTubeScopes.YOUTUBE), 
new Scope(YouTubeScopes.YOUTUBE_READONLY), new Scope(YouTubeScopes.YOUTUBEPARTNER))
                    .requestEmail()
                    .build();
                    
mGoogleApiClient = new GoogleApiClient.Builder(this)
                .enableAutoManage(LoginActivity.this, this)
                .addApi(Auth.GOOGLE_SIGN_IN_API, gso)
                .build();
```

<br>

### 3) ___GoogleAccountCredential___ 을 이용해 AccessToken 획득
> 이전 단계에서 얻어 온 Account(권한을 허용한 계정) 를 이용해 AccessToken 을 획득 할 수 있다. Token 은 ___Credential.getToken()___ 메소드를 이용해 얻을 수 있다.
<br>

```
// get credential info from google account
GoogleAccountCredential credential = GoogleAccountCredential
.usingOAuth2(getApplicationContext(), Arrays.asList(SCOPES));

credential.setSelectedAccount(account);

// ...

// in asynctask
credential.getToken();
```
<br>

###### ___주의할 점)___ Credential.getToken() 은 반드시 ___Working Thread___ 에서 호출되어야 한다. 해당로직이 _데드락_ 을 야기할 수 있기 때문이다. 실제로 ANR을 경험하였다.
<br>

### 4) AccessToken 과 함께 원하는 API 호출
> API 를 호출하는 방식에는 크게 두가지 방식이 있다.
###### API 문서에는 보안 상 Header 에 실어보내는 방식을 권장하고 있다.
###### Header 에 Token 을 실어 보낼때에는 무조건 "Bearer " 키워드와 함께 토큰을 보내주어야 한다.
- 첫째, Header 에 토큰을 실어 보내는 방식
- 둘째, 요청 쿼리문에 토큰을 함께 전달하는 방식
<br>

> Retrofit
```
@GET("youtube/v3/subscriptions")
    Call<YoutubeSubscriptionData> subscriptionList (
    @Header("Authorization") String auth, 
    @Query("part") String part, 
    @Query("maxResults") int maxResults, 
    @Query("mine") boolean mine);
```
<br>

# 4. 유용했던 자료
### 1) google OAuth 2.0 Playground
> 복잡한 OAuth 인증과정을 단계별로 체험해 볼 수 있다. 뿐만아니라 실제 이용가능한 데모 Token 또한 얻을 수 있다.
[OAuth 2.0 PlayGround](https://developers.google.com/oauthplayground/)
<br>

### 2) google API Explorer
> 다양한 API 의 요청 결과를 확인 할 수 있으며, 요청 파라미터에 따른 결과값의 변화를 빠르게 테스트 해볼수 있는 장점이 있다.
[Google API Explorer](https://developers.google.com/apis-explorer/#p/)


