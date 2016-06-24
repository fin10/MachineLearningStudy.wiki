**Max-over-time pooling**<br/>
convolutional layer의 각 feature map에서 가장 큰 값 한개만 가져오는 방법. 문장 길이의 변화에 영향을 받지 않는다.

**dropout regularization**<br/>
DNN에서 overfitting을 방지하기 위한 방법으로 hidden layout안에 몇몇 unit들을 생략한다.

**input/output gates**<br/>
vanishing gradient를 해결하기 위해서 node의 사용유무를 변경한다.

**pretraining**<br/>
딥러닝에서 초기 layer의 node들을 unsupervised learning으로 initial 값을 설정한다.<br/>
(backpropagation으로 w를 업데이트할 때 너무 많은 layer로 인하여 초기 layer의 node들이 학습되지 않는 문제가 있다.)

**Graphical Model**<br/>
확률 변수 간의 독립성을 그래프로 표현<br/>
확률 변수는 마디(node)로 표현되며, 확률 변수 간의 조건적 독립성(conditional independency)은 모서리(edge)로 표현된다.

**bias**<br/>
평균적으로 가설 h(x)가 얼마나 실제 현상 y(x)와 떨어져 있느냐<br/>
bias가 낮을수록 실제 현상에 유사하며, bias가 높을수록 실제 현상과 멀어진다.

**variance**<br/>
ariance가 높을수록 데이터들이 평균과 멀리 떨어져있고, variance가 낮을수록 데이터들은 평균과 가깝게 분포하여있다.<br/>
bias와 trade-off 관계

**Robustness**<br/>
잘못된 데이터가 들어와도 시스템이 크게 변하지 않는 것

**Outlier**<br/>
잘못된 데이터