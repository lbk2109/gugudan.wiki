학습 목표
•지금까지 학습한 내용을 활용해 한 단계 더 난이도가 있는 문제를 구현하는 경험을 한다.

최종 요구사항 1
•사용자가 입력한 값에 따라 크기가 다른 구구단을 계산해 출력한다.
•예를 들어 사용자가 8을 입력하면 팔팔단, 19를 입력하면 십구십구단(2 * 1에서 19 * 19)을 계산해 출력한다.
•이 요구사항은 앞의 실습을 소화했으면 구현할 수 있기 때문에 생략한다.

최종 요구사항 2
•사용자가 입력한 값에 따라 크기가 다른 구구단을 계산해 출력한다.
•예를 들어 사용자가 “8,7”과 같은 문자열을 입력하면 팔칠단을 구현한다. 팔칠단은 2 * 1 ... 2 * 7, 3 * 1 ... 3 * 7, ... , 8 * 1 ... 8 * 7 까지 구현하는 것을 의미한다.

힌트
•사용자가 입력한 값을 문자열(String)로 받는다.
Scanner scanner = new Scanner(System.in);
String inputValue = scanner.nextLine();

•사용자가 입력한 값을 쉼표(,)를 기준으로 분리한다.
String[] splitedValue = inputValue.split(",");

•쉼표를 기준으로 분리한 문자열을 숫자로 변환한다.
int first = Integer.parseInt(splitedValue[0]);
int second = Integer.parseInt(splitedValue[1]);

•2중으로 반복문(for 또는 while)을 실행해 곱셈 결과를 화면에 출력한다.

