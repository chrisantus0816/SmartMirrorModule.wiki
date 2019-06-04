# System Implementation and Architecture
***
<img width="300" alt="스크린샷 2019-06-04 오후 5 19 53" src="https://user-images.githubusercontent.com/33092371/58862962-ca8aab00-86ec-11e9-91c7-8004bd047a08.png">
<img width="300" alt="스크린샷 2019-06-04 오후 5 22 08" src="https://user-images.githubusercontent.com/33092371/58863103-16d5eb00-86ed-11e9-8ac8-1e88b0f466ae.png">


                  Figure1                         Figure2


***
## Suggested System and Implementation


Figure 1) shows the system and implementation structure. The proposed makeup guide system recognizes facial features in the incoming video through a webcam and analyzes facial features through a neural network. In addition, based on this analysis, augmented reality technology was used to propose a makeup guideline suitable for the user, and a beauty mirror was manufactured by attaching a half mirror to the LCD display to show it in real time. Details of the proposed system are as follows.


***


## Software Architecture


Figure 2) shows the software architecture of the proposed system. The proposed system is divided into three parts. 1) face recognition, 2) face type analysis and classification 3) 3D makeup guideline proposal.
Face Detection module detects many feature points such as jaw, mouth, nose, eyes, eyebrows, etc. from the user's face through WebCamTexture by using a webcam and displays it in real time . Specific points associated with each other, such as facial contours, eyes, and lips, are linked.

***