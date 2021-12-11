This task, along with its experimental evaluation, was carried out mainly by [Yige Sun].

> Yeah, to increase the readability, let's start from a story.
> I am an materials scientist working on energy storage. I am familiar with beakers and lab work.
> My only experiences with coding is learning C++ years before to pass the exam... Zero experiences of Machine Learning and Robot. Happy.
> 
> I started to learn 3D printing in 2019 and was very lucky to get access to various of 3D printers (Form2, MarkForged M2, UltimakerS5, Photocentric, Solidscape).
> I spent about half a year to learn each of them from scratch: two FMD, one SLA, one DoD, one DLP.
> I got familiar with different filaments, resins and print heads. Each printer has its own advantages and limitations (avoiding the word 'disadvantages').
> Then I was able to fix some problems with them and do maintenance. Also able to match the application with printers (from materials and resolution point of view). A bit proud. 
> 
> Then 2020 was a bit special. I had more time to hug my computers and explore coding. From MatLab to Python, step by step, all small tasks. In 2020, I gained more programme skill. 
> 
> So in the skill set pocket, there is '3D printing', and there is 'programming'. Let's try to find some interesting application to merge them together and learn from practice! Yeah! ROBOT!
> 
> Then I found the university society OxRAM and their RobotArm project. I love this team. All team members are very patient with all my questions. I started my very first Robot and Machine Learning journey. 

**Note:** the machine learning training process is carried out using [YOLO] and following [this tutorial][YOLO-tutorial].

# Labelling images (with LabelImg)

The first step is to label the images. The package that I am using is [LabelImg] on Mac. 

<p align="center">
<img width="1432" alt="image" src="images/computer-vision/120902137-9d07cd80-c636-11eb-9054-16785963e0c3.jpg">
</p>

The annotation was saved in a TXT file in the same folder. All images were labeled in the same way. 
All the labeled images along with the annotation are saved in a folder and compress in a ZIP file.

# Trials on Pawn recognition

## First test on 30 images

Believe me, it is always good to start from a small amount of data to try and get a feeling of the workflow. 
I got **30 images** and labelled them one by one. And then did the training for **half an hour**.
After some debugging, there was no error message anymore! Although it was only able to recognize the pawn in the following "easy" image.

<p align="center">
<img width="76" alt="image" src="images/computer-vision/120901414-9414fd00-c632-11eb-8ce7-ea6be6b7b0fc.jpg">
</p>

## Increase the size of testing data (67 images)

It seems that the previous methodology works. Now let's increase the size of testing data set to **67 images**, and train the model for **6 hours**.
The results show both success and fail cases.

### Success cases

1. All images with only one pawn can be recognized.

<p align="center">
<img width="51" alt="image" src="images/computer-vision/120902551-ece79400-c638-11eb-9eab-983cefb0dc03.jpg">
</p>

2. Pawns in different focal planes can be recognized

<p align="center">
<img width="203" alt="image" src="images/computer-vision/120902582-143e6100-c639-11eb-9246-3b7c4d6f89d6.jpg">
</p>

3. Pawns in different tilting angles can be recognized

<p align="center">
<img width="282" alt="image" src="images/computer-vision/120902612-3637e380-c639-11eb-8446-511d332fca72.jpg">
<img width="234" alt="image" src="images/computer-vision/120902616-3df78800-c639-11eb-810e-d203d1f6da04.jpg">
</p>

4. Pawns from different camera angles can be recognized

<p align="center">
<img width="217" alt="image" src="images/computer-vision/120902571-04bf1800-c639-11eb-8616-c2d7ea513cfa.jpg">
<img width="106" alt="image" src="images/computer-vision/120902626-46e85980-c639-11eb-8f8e-3e03dc943d5b.jpg">
<img width="160" alt="image" src="images/computer-vision/120902816-62079900-c63a-11eb-9b8c-7816cea18068.jpg">
</p>

5. A pawn among other chess pieces can be recognized

<p align="center">
<img width="98" alt="image" src="images/computer-vision/120902632-5667a280-c639-11eb-8613-fdad5f5482ca.jpg">
<img width="175" alt="image" src="images/computer-vision/120902640-654e5500-c639-11eb-8b94-d09929feeb74.jpg">
</p>

### Fail cases

1. It can't recognize a pawn behind another object

<p align="center">
<img width="204" alt="image" src="images/computer-vision/120902662-78612500-c639-11eb-810a-e87fe56ca673.jpg">
</p>

2. In some cases, it can't recognize a pawn in a different focal plain

<p align="center">
<img width="184" alt="image" src="images/computer-vision/120902687-a0e91f00-c639-11eb-938d-d4ff4e85bb08.jpg">
<img width="153" alt="image" src="images/computer-vision/120902678-962e8a00-c639-11eb-9f6f-a73d4c4865ec.jpg">
</p>

3. It can't distinguish a pawn, when it is close to other chesspieces.

<p align="center">
<img width="182" alt="image" src="images/computer-vision/120903211-c9264d00-c63c-11eb-91c6-2cac0f998401.jpg">
</p>

4. It can't recognize a pawn when it is decorated with a crawn on top. 

<p align="center">
<img width="430" alt="image" src="images/computer-vision/120902704-b8c0a300-c639-11eb-86b9-b47c9b2f1989.jpg">
</p>

### Pacially success

1. In a darker image, and different focal planes, only some of the pawn can be recognized.

<p align="center">
<img width="385" alt="image" src="images/computer-vision/120902708-bf4f1a80-c639-11eb-8ac7-e46409f718d5.jpg">
</p>

2. Always succedes when the top part is easily distinguishable from the bottom part via color.

<p align="center">
<img width="620" alt="image" src="images/computer-vision/120902738-f6253080-c639-11eb-8537-5b2f2039fddd.jpg">
</p>

3. Always fails in some cases (the lighting is less real)

<p align="center">
<img width="476" alt="image" src="images/computer-vision/120903066-e870aa80-c63b-11eb-86c8-f529f6f4686c.jpg">
</p>

### Conclusions

1. It is recommended to design/3D print a chess piece where the top is easily distinguishable from the bottom.
2. From the failed cases, it is possible that the bottom of the pawn does not need to be labeled in the 1st step.

## Labelling to top of the pawn

Here we are using **63 training images** and **4 testing images**, labelling only the top of the pawn. 

<p align="center">
<img width="152" alt="image" src="images/computer-vision/120903098-181fb280-c63c-11eb-8e17-da1ae290c3d8.jpg">
</p>

Following the same training workflow, the learning results are much more reliable. All the previous failed cases succede now.

<p align="center">
<img width="228" alt="image" src="images/computer-vision/120903190-a136e980-c63c-11eb-8073-9db673a5d7f0.jpg">
<img width="240" alt="image" src="images/computer-vision/120903194-a5fb9d80-c63c-11eb-87aa-ead347e69b8c.jpg">
<img width="280" alt="image" src="images/computer-vision/120903195-aa27bb00-c63c-11eb-84ab-f1ad0f5e2e98.jpg">
<img width="242" alt="image" src="images/computer-vision/120903214-cf1c2e00-c63c-11eb-96d0-3f00bd740036.jpg">
<img width="235" alt="image" src="images/computer-vision/120903228-df340d80-c63c-11eb-9054-ff8e00530b91.jpg">
<img width="286" alt="image" src="images/computer-vision/120903235-e3f8c180-c63c-11eb-9e9a-0464eedd75ea.jpg">
<img width="236" alt="image" src="images/computer-vision/120903238-e65b1b80-c63c-11eb-8f08-58428b745c95.jpg">
</p>

Interestingly, although the pawns with a different focal plain can be recognized, the middle pawn with a crown is still a challenge. 

<p align="center">
<img width="532" alt="image" src="images/computer-vision/120903278-35a14c00-c63d-11eb-944c-401177180e8a.jpg">
</p>

Test images (the machine has never seen these images before):

<p align="center">
<img width="421" alt="image" src="images/computer-vision/120903453-19ea7580-c63e-11eb-8f82-c5b866a0d9c0.jpg">
<img width="265" alt="image" src="images/computer-vision/120903455-1e169300-c63e-11eb-81a8-64ab5f2e5970.jpg">
<img width="313" alt="image" src="images/computer-vision/120903457-2078ed00-c63e-11eb-9e79-a36cedc69add.jpg">
<img width="579" alt="image" src="images/computer-vision/120903459-22db4700-c63e-11eb-8b53-4d3657b370fc.jpg">
</p>

### Conclusion

1) Labelling the top only helps the following training
2) The training results are good enough for the robot arm to recognize the pawn in a real life image. 

### Limitation

Lack of training images. All the images are online resources.
Although I achieve a good training model with only 63 images, more training image will definitely increase the stability and realiablity of the model.

# Trials on Knight recognition

To apply the previous methodology on Knight recognition, 167 images are used as training data.
The results show that it is important that the images have a high-enough resolution, which relates to the camera attached to the robot arm and its reaction speed.

`tbc`

<!-- References -->

[Yige Sun]: https://github.com/hzgezi-lynette
[LabelImg]: https://github.com/tzutalin/labelImg
[YOLO]: https://pjreddie.com/darknet/yolo/
[YOLO-tutorial]: https://pysource.com/2020/04/02/train-yolo-to-detect-a-custom-object-online-with-free-gpu/
