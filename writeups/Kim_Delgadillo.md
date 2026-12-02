# Project 3 - Individual Reflection
**Kim Delgadillo | CS 2114 | Group 27**

Throughout this project, I became more aware of how the decisions we make at the beginning of the development process can influence our work later on. Although the main idea of our project remained the same, we made some changes to our original design as we implemented new features and identified different scenarios we hadn't initially considered.

At the beginning, I understood separation of concerns as simply giving each class a specific responsibility. However, when working on the estimated wait-time feature, I realized how much easier it was to implement something new when those responsibilities were already well defined. Having the queue within our model allowed us to implement the calculation in *CoffeeQueue* without having to significantly change the rest of our application. It also made the testing process easier since we could test the functionality independently from the view.

One thing I found challenging about MVC was having to make changes across multiple classes for a feature that initially seemed relatively simple. However, as we continued working on the project, I started to appreciate the organization it provided. We addressed this by keeping the calculation within the model and using the controller to communicate with the view. If I were to start over, I would make our original system diagram more detailed in terms of how the classes interact with each other.

Regarding GenAI, I think one of the biggest changes throughout the three projects has been the way I formulate my questions. Rather than just asking how to implement something, I've become more interested in exploring different approaches and understanding why one might be more efficient than another. For instance, when working on the wait-time feature, I used GenAI to explore the different factors that could influence the waiting time and identify potential edge cases. I found this particularly helpful because it made me consider scenarios I hadn't thought about before.

Overall, I think this project helped me develop a better understanding of software design beyond just its functionality. It made me reflect more on how I approach the development process and how being more intentional about my decisions can make a difference in the long run.
