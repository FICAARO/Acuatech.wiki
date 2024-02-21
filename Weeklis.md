## Week 1

For the first week we discussed about the base of the project we previously had, what aspects we want to maintain and what new things we'll add in the future.

We decided on a (large) list of features we would like to include in the project, this features are subject to change but they shows the main idea for the project. We hand-picked a couple to show as an example:

- AI Chat assistant for shopping experience
- Customizable 3D model of the fish tank
- Fish tanks with configurable automatic regulations based on sensors
- AI integration to analyze fish diseases from a photo
- Profile dashboard that allows monitoring from the tank owner

Finally, for the project structure, we decided to pick a leader for each side of this project, this is to ensure an order in the implementation of the features and ease communication in the moment of interaction between the sides.

- **Front-end**: Sara
- **Back-end & AI**: Victor
- **Electronics & IoT**: Nicolas


#  week 2


### Product visión:



[Vision](https://github.com/FICAARO/TiendaPeces/blob/main/docs/Vision.png?raw=true)


Aquatech is a software development service for aquarium enthusiasts who have to manage their aquariums effortlessly. It is called Aquatech and is designed to address the need for easy aquarium management. Unlike its main competitor, our product, Aquatech, stands out with its comprehensive solution for smart home aquarium automation, fish health monitoring, and a thriving community. This unique combination provides a competitive differential, offering users a seamless and enjoyable experience. Aquatech is the ideal choice for those who seek a user-friendly interface and advanced features, making aquarium management a breeze.

Related work:
 
 *  https://www.felixsmart.com/
 * https://www.vidaacuatica.com.co/
 * https://www.selvadentro.co/
 * https://www.miacuariodulce.com.co/
 * https://www.pezeraacuario.com/shop/
 * https://eluniversodelospeces.com/
 
###  Requirement table

| #   | Condition                                                                                     | System                                     | Priority | Activity                   | Object                        | Conditionality in Object | Complementary Details                                                  | Verification Criterion (Adjustment) of the Requirement | Full Requirement                                                                                             |
| --- | --------------------------------------------------------------------------------------------- | ------------------------------------------ | -------- | -------------------------- | ----------------------------- | ----------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 1   | WHILE creating a user account                                                                 | THE system                                 | SHALL    | autonomously verify        | and ensure the uniqueness of the chosen username                     |                         | WHILE creating a user account the system shall autonomously verify and ensure the uniqueness of the chosen username                                                 |
| 2   | WHILE filtering products                                                                      | THE virtual store system                  | SHALL    | display results based on   | applied filters.                                                      |                         | WHILE filtering products the virtual store system shall display results based on applied filters.                                                                   |
| 3   | WHEN reviewing a product                                                                      | THE system                                 | SHALL    | display user-provided      | reviews and ratings.                                                 |                         | WHEN reviewing a product the system shall display user-provided reviews and ratings.                                                                                   |
| 4   | In case of a payment                                                                         | THE system                                 | SHALL    | utilize either an API or   | an artisanal method based on user preference.                        |                         | In case of payment the system shall utilize either an API or an artisanal method based on user preference.                                                             |
| 5   | IN CASE the IA detects dirty water                                                           | THE aquarius system                       | SHOULD   | BE ABLE to send            | an alert to the web system                                           |                         | IN CASE the IA detects dirty water the aquarius system should be able to send an alert to the web system                                                              |
| 6   | DURING the exploration of the virtual store                                                  | ALL fish in the store                     | SHOULD   | have a detailed            | description.                                                          |                         | DURING the exploration of the virtual store all fish in store should have detailed description                                                                      |
| 7   | AS SOON as a user configures their aquarium                                                  | THE system                                 | SHOULD   | recommend products based  | on user preferences.                                                 |                         | AS SOON as a user configures their aquarium the system should recommend products based on user preferences.                                                         |
| 8   | AFTER detecting abnormal fish behavior                                                       | THE system                                 | SHALL    | alert users and identify  | potential diseases.                                                  |                         | AFTER detecting abnormal fish behavior the syste shall alert users and identify potential diseases.                                                                  |
| 9   | DURING the configuration of a fishtank                                                       | THE system                                 | SHALL    | allow users to customize  | tank specifications.                                                  |                         | DURING the configuration of a fishtank the system shall allow users to customize tank specifications.                                                                |
| 10  | AFTER configuring privacy settings                                                            | THE users                                  | SHALL    | receive immediate         | confirmation of their configured preferences                        |                         | AFTER configuring privacy settings the users shall receive immediate confirmation of their configured preferences.                                                  |
| 11  | WHILE seeking assistance from chatbot                                                         | THE system                                 | SHALL    | promptly respond with the  | IA generated chatbot                                                  |                         | WHILE seeking assistance from chatbot the system shall promptly respond with the IA generated chatbot                                                                  |
| 12  | AFTER assistance is provided                                                                  | THE system                                 | SHALL    | request user feedback for | continuous improvement.                                               |                         | AFTER assistance is provided the system shall request user feedback for continuous improvement.                                                                       |
| 13  | WHILE configuring sensors                                                                    | THE system                                 | SHALL    | offer real-time status    | updates to ensure seamless integration.                              |                         | WHILE configuring sensors the system shall offer real-time status updates to ensure seamless integration.                                                           |
| 14  | AS SOON as the user configures the feeding schedule                                           | THE aquarium system                       | SHALL    | automatically feed the    | fish at specified intervals, ensuring timely and consistent nourishment. |                         | AS SOON as the user configures the feeding schedule the aquarium system shall automatically feed the fish at specified intervals, ensuring timely and consistent nourishment. |
| 15  | AFTER the user realizes the payment                                                          | THE point of sale subsystem               | SHALL    | automatically send        | the payment recimenet verification to the user                       |                         | AFTER the user realizes the payment THE point of sale subsystem shall automatically send the payment recimenet verification                                                   |
| 16  |                                                                                               | THE system                                 | SHALL    | provide the guest with    | the ability to place his order                                       |                         | THE system shall provide the guest with the ability to place his order                                                                                                 |
| 17  |                                                                                               | THE point of sale subsystem               | SHALL    | be able to read a valid   | credit card from a branch's dataphone                               |                         | THE point of sale subsystem SHALL be able to read a valid credit card from a branch's dataphone                                                                       |
| 18  | IF the user enters incorrect credentials during login THEN                                   | THE system                                 | SHALL    | display an authentication | error message                                                         |                         | IF the user enters incorrect credentials during login THEN THE system SHALL display an authentication error message                                                     |
| 19  |                                                                                               | THE web application                       | SHALL    | support user authentication  | including sign-up functionality                                       |                         | THE web application SHALL support user authentication including sign-up functionality                                                                               |
| 20  |                                                                                               | THE web application                       | COULD    | PROVIDE THE users WITH THE ABILITY TO | edit their profile information                                        |                         | THE web application COULD PROVIDE THE users WITH THE ABILITY TO edit their profile information                                                                         |
| 21  |                                                                                               | THE system                                 | MUST     | complete the user         | authentication within 5 seconds under normal lad conditions           |                         | THE system MUST complete the user authentication within 5 seconds under normal lad conditions                                                                        |

## Week 3

Nicolas did the circuit schematic and the code that monitors all the sensors. Currently he is making the connection with InfluxDB to store all the readings. 

Sara completed the mock-up of the website. Currently she is working on modifying the code we already had to fit this new design.

Victor has been adapting the back-end to fit the new requirements. Currently he is researching about SAM; a tool for AI-assisted health monitoring via pictures.

### Technologies

### InfluxDB

We chose to make use of InfluxDB mainly because we already had easy access to a server with this database, but also because its a recommended tool for storing micro controller data since it has a storage that keeps track of insertion time, which makes it ideal when working with sensors 

## SAM

**Image Classification:** Identifies the overall health status of a subject (healthy or diseased) based on visual features.

**Image Segmentation:** Isolates specific symptoms (lesions, discoloration) for a more precise diagnosis.

**Reason for Choosing Sam:** We believe Sam's advanced capabilities will make it an ideal tool for our project.