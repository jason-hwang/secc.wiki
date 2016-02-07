Icecream은 distcc를 기반으로 하는 SUSE에 의해 만들어졌다.

> _** SUSE Linux 배포판은 컴퓨터 운영 체제이다. 리눅스 커널을 최상위로 하여 만들어졌으며 다양한 프로젝트로부터 나온 시스템 소프트웨어와 응용 소프트웨어를 포함하여 배포한다. 수세 리눅스는 본래 독일에서 나왔으며 주로 유럽에서 개발된다._

Distcc처럼, Icecream은 병렬 빌드를 허용하는 원격 머신의 분산 빌드로부터 jobs을 컴파일 한다.
그러나 distcc와는 다르게, Icecream은 fastest free server(여유 있는 자원)에 동적으로 작업을 할당하는 중앙 서버를 사용한다.
이 장점은 주로 공유된 컴퓨터들로 하여금 이롭게 한다. 만약 당신이 오직 X Machines의 사용자일 경우, 당신은 그것들을 완벽하게 제어할 수 있다.


Icecream was created by SUSE based on distcc. 
Like distcc, Icecream takes compile jobs from a build and distributes it among remote machines allowing a parallel build.
But unlike distcc, Icecream uses a central server that dynamically schedules the compile jobs to the fastest free server. 
This advantage pays off mostly for shared computers, if you're the only user on x machines, you have full control over them.

출처
https://ko.wikipedia.org/wiki/%EC%88%98%EC%84%B8_%EB%A6%AC%EB%88%85%EC%8A%A4
https://github.com/icecc/icecream