3*5 픽셀을 읽어와서 어떤 숫자인지 알아맞추는 알고리즘
칸이 비어있으면 1 채워져있으면 -1리턴
링크는 1로 리턴되면 그대로 -1로 리턴되면 색 반전
hidden layer에서 음수값을 받으면 다음 layer로 리턴
양수값일 경우 0을 리턴하고 사용안함

![My Unicorn](https://github.com/asdfghjkkl11/artificial-neural-nerworks/blob/master/%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98.png )
# input layer
3*5의 픽셀을 행렬로 가져온다 input[3][5]
# hidden layer 1
input픽셀을 한줄씩 합친다 hidden1[5][4]
000 001 010 100 == 4
# hidden layer 2
hidden layer1의 색을 반전시켜서 경우의 수를 두배로 늘린다 hidden2[5][8]
# hidden layer 3
hidden layer 2의 값들을 합친다 hidden3[51]
0=6 1=18 2=1 3=2 4=8 5=1 6=1 7=12 8=1 9=1 == 51
# ouput layer
hidden layer 3의 결과에 맞는 숫자를 리턴한다