Welcome to the OmdbApp wiki!

![Movie List](https://i.im.ge/2021/08/01/L0gfa.png) ![Movie Detail](https://i.im.ge/2021/08/01/L0RrJ.png)

This application consists of 2 screens, Movie List (with infinit scroll function) and Movie Details
<br>This application uses MVVM as the architecture pattern.
Here are the details of the tech used :
1. Kotlin (Flow & Coroutines also)
2. MVVM
3. Jetpack Navigation
4. Hilt (Dependency Injection)
5. Retrofit (for fetch api)
6. Glide
7. Unit test
8. Instrumented test
9. MockWebServer


### Project Structure
For Clean Architecture, this project is divided into 3 layers : data, domain and presentation

![layer structure](https://i.im.ge/2021/08/01/L0VMz.png)

### Unit Test
In this project also cover unit test for both movies view model and detail movie view model

![unit test movie list](https://i.im.ge/2021/08/01/L04uh.png)![unit test detail movie](https://i.im.ge/2021/08/01/L5MQD.png)

### Instrumented Test
In this project also cover instrumented test for both movie list fragment and detail movie fragment

![instrument movie list](https://i.im.ge/2021/08/01/L5QI4.png)![instrument detail movie](https://i.im.ge/2021/08/01/L5TxC.png)
