f는 프레임 1프레임부터 10프레임까지

t는 각 프레임의 공던지는 차수 각 프레임마다 2번씩 공을 던진다.

단 f가 10일 때 경우에 따라 3번까지 던질 수 있다. 

​

매번 공을 던지고 나면 점수계산하는 함수(calTotal)를 호출한다. 

각 데이터들은 다음과 같이 사용

thisScore : 사용자에게 입력받은 이번 회차에 굴린 공의 점수

result : 각 공을 굴린 점수를 저장한 배열 (사이즈 11 ~ 21) : 로직내 계산을 위한 용도

show : 각 공을 굴린 점수를 사용자에게 보여주기 위한 배열

            (spare, strike 표시 처리, 출력시 별도 로직을 넣지 않기 위해 배열에 입력할 때 별도로 저장함)

​

scoreByFrame : 각 frame별 점수. 

                            - 1회차 2회차에 던진 점수를 합한다.

                            - 2번 이전에 던진 공이 Strike일 때 각각에 thisScore를 더한 값을 저장

                            - 바로 이전에 던진 공이 spare처리가 됬을 때 이전 회차에 thisScore를 더한 값을 저장   

totalShow : 사용자에게 볼링 최종점수를 보여주기 위한 배열

                           - 각 프레임의 점수(scoreByFrame)를 누적시킨 점수들의 배열 : scoreByFrame의 점수가 계속 바뀌므로 함수가 호출될때마다 새로 정의 되어 새로 누적시켜 저장한다.

​

데이터 예시

  - 3프레임까지 공을 던졌을 때

<img width="708" alt="image" src="https://github.com/Jeong-SoRa/pythonBowling/assets/138327896/24fbdfc3-3645-4444-90d5-10cc2f83e24e">

<img width="713" alt="image" src="https://github.com/Jeong-SoRa/pythonBowling/assets/138327896/5c20519f-dc9b-47ce-a176-461852a2e9e3">


1-9프레임까지는 두번째 투구일 때만 점수를 totalShow를 계산한다. (각 프레임의 점수를 누적 계산처리)
첫번째 투구일때는 result에 각 점수를 담고, 이전 프레임이 spare처리했거나 2번 전의 프레임에서 strike를 했을 때 scoreByFrame을 다시 계산한다.
- striked인지 spare인지 확인하기 위해 result배열을 확인해야 하는데 데이터가 담기게 될 scoreByFrame과는 index가 다르기 때문에
t = 0일 때
(현재 프레임 *2 -1) = 이전에 던진 공 점수, (현재 프레임*-2) = 2회 이전에 던진 공의 점수로 접근할 수 있다.


단 10번째 프레임은 모든 투구일 때 계산한다.
