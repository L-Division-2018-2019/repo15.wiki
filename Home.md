# PAPER CUTTING MACHINE
## DESIGN PROCESS
### GATHERING PERTINENT INFORMATION
* Our aim is to design the miniature version of the automatic paper cutting machine. We gathered information through you-tube videos and google.
* The paper cutting machine is a recent development in the industrial world. The difficulty of making a successful machine of this kind to meet the new demands for accuracy,speed,convenience and safety, has been overcome gradually in recent years and there are now several machines quite efficient and adequate to meet these demands of the modern manufacture.
Most paper cutters come equipped with a finger guard to prevent users from accidentally cutting themselves or severing a digit while using the apparatus.
Different types of paper cutting machines are as follows:
1. Rotary Paper Cutters
2. Guillotine Paper Cutters
3. Stack Paper Cutters
4. Hydraulic Paper Cutters
5. Corner Cutters
6. Form Cutters
* Web pages related to our projects are as follows:
1. you tube
2. acrylicsindia.com
3. 4pcb.com
4. instructables.com
5. printwiki.org
6. all3dp.com
7. mechtronics.com
8. engineersgarage.com
9. forum.arduino.com
10. forums.adafruit.com
11. nevonprojects.com
12. pcbcart.com
13. techopedia.com
14. machine-solution.com
* The main components that are needed for our project are as follows:
1. **PCB** :A Printed Circuit Board(PCB) mechanically supports and electrically connects electronic components.
A basic PCB consists of flat sheet of insulating material,a layer of copper foil,circuit tracks and pads for connections. 2. **Acrylic sheet**: It is a transparent thermoplastic often used in sheet form as a light weight or shatter-resistant alternative to glass. 
3. **PVC Foam Sheet**: It is a light weight, compressed foam board used extensively in the display and exhibition industry. The material is generally used in short term print or as backing board to exhibition.
4. **Arduino board**:It is an open source electronic platform based on easy to use hard ware and software and are able to read inputs-light on a sensor a finger on a button and turn it into a output, activating a motor, turning on an LED publishing something online,and by sending a set of instructions to the micro controller on the board, so basically it works an a c programming language and its process.(www.arduino.cc/en/guide)
5. **Moter with slider**:The motor we use here is with a slider which when connected to electric source which will help to cut the paper when given commend in a specific order.
6. **Blade**:which plays a major role in cutting the paper.
7. **Roller**:the type of roller which will set the paper in a correct position for further purpose 
                                        table[1]

*                                  * * TABLE 1 INFORMATION COLLECTED BY VARIOUS SOURCES**


      <table>
         <tr>
            <th>Components or Parts used</th>
            <th>         Mechanism/working Principle Identified</th>
            <th>Links</th>
         </tr>
         <tr>
            <td>Arduino Mega</td>
            <td>The Arduino Mega is a microcontroller board ). It contains everything needed to support the microcontroller</td>
            <td>www.digikey.in</td>
         </tr>
         <tr>
            <td> Motor Driving  </td>
            <td>It is a typical Motor driver or Motor Driver IC which allows DC motor to drive on either direction,it can drive small and quiet big motors as well.</td>
            <td>www.rakeshmondal.info<td/>
         </tr>
         <tr>
         <td>IC Sensor</td>
         <td>An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object.</td>
         <td>www.elprocus.com</td>
         </tr>
         <tr>
         <td>Ultrasonic sensor</td>
         <td>Ultrasonic Sensors measure the distance to the target by measuring the time between the emission and reception.</td>
         <td>www.keyence.com</td>
         </tr>

      </table>


* Nowadays, there is a lot of competition in the Market. So there is need of developing a new method or process for effective manufacturing.That process should fulfill the requirement about accuracy Productivity.
One such process is ****Geneva Mechanism****
![1](https://www.kitsguru.com/image/data/mechanical/LGME037/paper%20cutter.JPG)
        ****GENEVA MECHANISM****
The Geneva drive is a gear mechanism that translates a continuous rotation movement into intermittent rotary motion.The Geneva drive is also called a "Maltese cross mechanism" due to the visual resemblance when the rotating wheel has four spokes, since they can be made small, and are able to withstand substantial mechanical stress.[2]

Another Process is ****Lever Crank Mechanism****

![](https://nevonprojects.com/wp-content/uploads/2017/03/Automatic-Paper-Cutting-Using-Geneva-Mechanism.png)

            ****LEVER CRANK MECHANISM****
 The paper cutting is done by crank and lever mechanism. After cutting, the spring connected to the cutter will bring the cutter back to its original position. The main purpose of this machine is to reduce time for marking the papers. Hence, this machine is working fully based on timing.
* OBSERVATIONS:




![](http://img.weiku.com/IMG_1/0000/059/373Jumbo-Reel-Paper.jpg)

           [1] ******INDUSTRIAL PAPER CUTTING MACHINE******(It costs around Rs.1,00,000)



![](https://i.ytimg.com/vi/O6y3RNKD-5w/maxresdefault.jpg)

          [2] ******PAPER CUTTING MACHINE IN OFFICES******(It costs about Rs.95,000)


![](https://rukminim1.flixcart.com/image/612/612/jmqmpow0/paper-cutter/t/4/u/guillotine-12-inch-a4-size-guillotine-paper-cutter-loggas-original-imaf9ht8qcfdkvty.jpeg?q=70)

          [3] ******GOLD LEAF A4 PAPER CUTTER******(It costs Rs.1000)

![](https://qa.pricenacdn.com/files/images/products/original/47/Full-Metal-Base-with-Magnetic-Paper-Guide-Sword-A4-Size-Paper-Cutter-Trimmer-OS-EQ010-04_4970235_3ee878a865207ff7882343149f7b2b92.jpg)
                         
                               [4] ******MAGNETIC PAPER CUTTER******(It costs RS.900)

![](http://freshmedia.info/wp-content/uploads/2018/11/portable-paper-cutter-portable-paper-cutting-machine-paper-cutter-paper-trimmer-handmade-slitter-portable-paper-cutter-scrapbooking-portable-guillotine-paper-cutter.jpg)
                              
                               [5] ******PORTABLE PAPER CUTTERS******(It costs Rs.400)







******CITATIONS******
[1] (https://www.kitsguru.com/image/data/mechanical/LGME037/paper%20cutter.JPG)
[2] https://en.wikipedia.org/wiki/Geneva_drive#Kinematics
[3] (https://i.pinimg.com/originals/cb/3c/29/cb3c298fe911706d8de30b37e1c6b420.jpg)
[4] https://5.imimg.com/data5/LJ/KK/MY-15784574/automatic-paper-cutting-machine-500x500.jpg

****PROBLEM DEFINITION****
[1] **OBJECTIVE**: The main goal of our project is to cut the papers.
[2] **CONSTRAINTS**: The machine should cut maximum of ten papers at a time.
[3] **FUNCTIONS**:It should read the data of cutting paper such as number of papers,size etc
**"To design an interactive paper cutting machine which cuts the maximum of ten papers at a time by taking all the desired conditions of the required paper/papers."**




