<html>
<body>
<!--StartFragment--><h1 data-start="84" data-end="112" class="">9주차 - MQTT: 초음파 센서 실습 및 개요</h1>
<h2 data-start="114" data-end="127" class="">📌 MQTT 개요</h2>
<h3 data-start="129" data-end="142" class="">🔷 MQTT란?</h3>
<ul data-start="143" data-end="320">
<li data-start="143" data-end="188" class="">
<p data-start="145" data-end="188" class=""><strong data-start="145" data-end="184">Message Queuing Telemetry Transport</strong>의 약자</p>
</li>
<li data-start="189" data-end="239" class="">
<p data-start="191" data-end="239" class=""><strong data-start="191" data-end="206">경량 메시지 프로토콜</strong>로, <strong data-start="209" data-end="239">IoT 환경에서 센서와 장치 간의 통신에 최적화</strong></p>
</li>
<li data-start="240" data-end="320" class="">
<p data-start="242" data-end="320" class="">TCP/IP 기반으로 작동하며, <strong data-start="260" data-end="313">퍼블리셔(Publisher), 브로커(Broker), 서브스크라이버(Subscriber)</strong> 구조를 가짐</p>
</li>
</ul>
<h3 data-start="322" data-end="337" class="">🔷 MQTT의 특징</h3>
<ul data-start="338" data-end="534">
<li data-start="338" data-end="366" class="">
<p data-start="340" data-end="366" class=""><strong data-start="340" data-end="347">경량성</strong>: 작은 코드 및 낮은 대역폭 요구</p>
</li>
<li data-start="367" data-end="418" class="">
<p data-start="369" data-end="418" class=""><strong data-start="369" data-end="384">발행/구독 기반 통신</strong>: 클라이언트 간 직접 통신 없이 브로커를 통해 메시지를 전달</p>
</li>
<li data-start="419" data-end="534" class="">
<p data-start="421" data-end="472" class=""><strong data-start="421" data-end="448">QoS(Quality of Service)</strong> 지원: 메시지 전송 품질 수준을 선택 가능</p>
<ul data-start="475" data-end="534">
<li data-start="475" data-end="491" class="">
<p data-start="477" data-end="491" class="">QoS 0: 한 번만 전송</p>
</li>
<li data-start="494" data-end="512" class="">
<p data-start="496" data-end="512" class="">QoS 1: 최소 한 번 전송</p>
</li>
<li data-start="515" data-end="534" class="">
<p data-start="517" data-end="534" class="">QoS 2: 정확히 한 번 전송</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="536" data-end="551" class="">🔷 주요 용어 정리</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
용어 | 설명
-- | --
Broker | 메시지를 중개해주는 서버
Publisher | 메시지를 발행하는 장치/클라이언트
Subscriber | 메시지를 구독하고 수신하는 장치/클라이언트
Topic | 메시지가 전달되는 채널 또는 주소
Payload | 전송되는 실제 데이터

</div></div><!--EndFragment-->
</body>
</html>