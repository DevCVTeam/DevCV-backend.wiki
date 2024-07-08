## 💭 문제 인식

기존 Security 없이 로그인과정을 구현했지만 Security의 필요성을 느껴 구현하던 도중 Authentication 과정에서 문제가 발생하였다.

원래대로라면, 

`회원로그인 → AuthService → UserDetailsService → JwtFilter Authorization → AccessToken, RefreshToken 응답`

과정을 거쳐 Authentication/Authorization 과정이 이루어지는데 UserDetailsService에서 어찌된 이유인지 **NumberFormatException**이 발생하였다.


## 🛠️ 문제 해결시도

### 📍첫 번째로, 로그를 확인해보았다.

로그를 확인해보니, User Class에서 memberId 를 String에서 Long Type으로 변경할 수 없다고 나와있었다.

### 📍두 번쨰로, 디버깅을 해보았다.

문제가 User Class에서 일어났으니, 해당 부분을 중단점을 찍어 디버깅해보았다.

Authentication 이 진행될 때, User Class에 들어가는 Name 부분이 memberId가 아니라 email이 들어가는 것을 볼 수있었다..

처음에는, Security User Class에서 Member에 대한 객체를 주입시켜주면 자동으로 해주지 않을까 생각하여 시도하였던것인데, 인증에 필요한 정보들은 Custom Class로 만들어 사용해야할 필요성을 느꼈다..!

## ✅ 해결 방법

### 📝 CustomUserDetails 작성.

다른 클래스에서도 인증된 사용자에 대한 email, memberId, role, 정보가 필요하기 때문에, CustomUser를 만들어 사용하였다.
아래는 해당 CustomUser 클래스입니다.
