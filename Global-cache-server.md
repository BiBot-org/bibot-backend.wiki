
<h2>Global cache server 구축</h2>

*   redis와 spring-boot-cache를 통해 Global cache server를 구축하였습니다.
    
*   build시 common-module에서 cache가 정의되고 각 서비스에서 접근할 수 있습니다.
    
*   요청의 부하 방지를 위해 서비스들은 pod를 나눌 수 있고 이 과정에서 local cache로 접근하게 될 경우 <br>각 pod는 분산처리 되는 요청에 따라 pod별 cache의 data가 달라질 수가 있습니다.
    
    *   이를 해결하기 위해 서비스의 상위 모듈에 cache를 설정하였습니다.
        
    *   각 서비스별 read 기능에 캐싱 처리를 진행하였습니다.
<hr>

*   22:40 ~ 22:41 구간은 캐싱 처리를 하지 않았습니다.
    
*   22:43 ~ 22:44 구간은 캐싱 처리를 진행하였습니다.<br><br><br>  


<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/0c43cc41-e4f9-4977-8b8b-fd2d8769b09d" width="700" />

**CPU 사용량과의 관계.**


*   캐시는 자주 사용되는 데이터를 메모리에 저장하여 CPU가 데이터를 메모리에서 직접 읽습니다.
    
*   CPU가 하드 디스크에서 정보를 가지고 오지 않아도 되기 때문에 CPU 사용량이 줄어듭니다.<br><br><br>
    
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/3025e6a0-f031-43af-8831-c5a5b867b8cd" width="700" />



**Direct Buffers와의 관계.**

*   Direct Buffers는 CPU가 메모리에서 데이터를 읽는 데 사용하는 작은 메모리 영역입니다.
    
*   Direct Buffers는 캐시와 함께 사용되며, 캐시를 사용하면 Direct Buffers가 증가합니다.<br><br><br>
    
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/9520016f-3bb1-4e33-89cf-b6c44d20141d" width="700" />



**Memory와의 관계.**

*   캐싱을 사용하면 메모리 할당 및 프로모션 작업이 증가합니다.<br><br><br>
    
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/3c2c07a4-de29-4229-ab08-263247080494" width="700" />



**Classes Loaded와의 관계.**

*   캐싱 처리를 적용할 때 클래스 로드의 증가가 발생할 수도 있습니다.
    
*   캐싱을 구현하기 위해 사용하는 라이브러리, 프레임 위크에서 자체적인 캐싱 기능을 사용한다면 관련된 클래스들이 추가로 로드될 수 있으며, 캐시 키/ 값의 직렬화, 역직렬화를 수행하는 관련 클래스들이 로드될 수 있습니다.<br><br><br>
    
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/a8bd2c92-ad29-4171-8a30-7cbf2aa22f25" width="700" />



**DB Connection(Hikari)와의 관계.**

*   Hikari Connection과 캐시는 모두 데이터베이스 성능을 향상 시키기 위해 사용되는 기술입니다.
    
*   Hikari Connection은 데이터베이스와 연결을 관리, 캐시는 자주 사용되는 데이터를 메모리에 저장하는 방식으로 DB 쿼리의 성능을 향상시키며, 서로 상호 작용이 가능합니다.
    
*   캐시를 사용하게 되면, DB에 쿼리를 요청하지 않게되므로 Connection 횟수가 감소하게 됩니다.<br><br><br>
    

<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/d2b1d90d-b8e1-412d-9969-1a061ae58ebe" width="950" /> <br>
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/85279ced-0d76-401f-9c2f-6dfb5d2aca84" width="950" /> <br>
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/e28c5361-3136-432e-81c0-fe946e5cd2f9" width="950" /> <br>
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/de3bbbba-9afa-4272-a220-9207d209703f" width="950" /> <br>
<img src="https://github.com/BiBot-org/bibot-backend/assets/118105474/4c0edd49-f0cb-4017-91aa-f54e036f3872" width="950" /> <br>


**캐싱 처리 결과.**

*   100명의 유저가 초당 1회씩 1000번의 요청을, 이후에는 1339명의 유저가 초당 1회씩, 1~4번의 요청을 보내는 상황입니다.
    
*   캐싱 처리된 api는 평균 속도(Average), 최소값(Min)이 빠르고, 분산 값(Std.Dev)이 낮습니다.
    
*   또한, 단위 시간당 요청 처리 속도(Throughput)값도 캐싱 처리된 api가 높게 나와, 성능 면에서 좋은 결과를 얻을 수 있었습니다.
