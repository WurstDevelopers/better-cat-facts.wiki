We forgot two pieces to allow us to pass actual data in the Post to our controllers.

The first is we needed a "FromBody" attribute next to our parameter in our controller method.

![Code Signature](https://cloud.githubusercontent.com/assets/6256765/20237885/66dc19aa-a8a4-11e6-81fe-7078061f1334.png)

The next is we didn't specify what type of content the post body would contain. Without that it doesn't know how to deserialize our data.

![Using Fiddler](https://cloud.githubusercontent.com/assets/6256765/20237903/a494e4d4-a8a4-11e6-95e6-da793fea5517.png)

Another problem was that I was trying to use '[Route("api/catfact")]' at the top of the controller to make it so that all methods in that controller had that as a base url. This needed to be '[RoutePrefix("api/catfact")]'. I've corrected this.

So, with that I think you can save real cat facts dynamically this weekend. I've added stubs of a couple methods that I would like for you to try to complete.

Below are example of how you would access each of those methods:

**Post**
![Post Request](https://cloud.githubusercontent.com/assets/6256765/20237985/8c59a86c-a8a6-11e6-97f6-72ab412938db.png)

**Get**
![Get Request](https://cloud.githubusercontent.com/assets/6256765/20237990/afb3b83e-a8a6-11e6-9ced-75f1dd59e5a8.png)

**Delete**
![Delete Request](https://cloud.githubusercontent.com/assets/6256765/20238161/93ffbb0c-a8aa-11e6-9d9e-da61d9cf785c.png)