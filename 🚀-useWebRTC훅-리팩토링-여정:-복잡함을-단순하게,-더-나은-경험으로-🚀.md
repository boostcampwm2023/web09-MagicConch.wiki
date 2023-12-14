# useWebRTC 훅의 모듈화가 필요했던 이유
![img_052](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/c5105ac5-dea6-4e4b-be0f-96549560fb57)

# 훅의 내부가 너무 복잡하다.
![img_053](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/6beeb35c-7e27-4b9a-84b6-202445fbdc42)

# 의존관계를 그려봐도 정말 복잡하다.
![img_054](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/66964ccf-cf64-4f6a-a3a7-3086acf4a61a)

# useWebRTC에서 모든걸 처리해주니 Props Drilling도 발생한다.
![img_055](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/10cf9405-d370-4512-9c14-2a56f178c6a0)

# 그래서 공통적인 부분을 추상화 해주었다.
![img_056](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/f4bc57d3-52c8-40b9-b66b-60bdf4394901)

# 그결과 의존관계가 단순해졌다.
![img_057](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/d8478445-319c-4ec2-b4f0-ae767d15749e)

# useWebRTC훅도 단순해졌다.
![img_058](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/44bbe87a-a43a-4908-bec9-7d758d29433a)

# 다시 비교해봐도 정말 단순해졌다.
![img_059](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/e0836fe7-c687-4637-988a-faed0abe2ede)

# 
![img_060](https://github.com/boostcampwm2023/web09-MagicConch/assets/43428643/00c086e0-988b-4b6e-b2b2-8f51a78cfb56)

