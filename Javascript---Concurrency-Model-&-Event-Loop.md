Philip Roberts - [video](https://www.youtube.com/watch?v=8aGhZQkoFbQ)  

1. What is Javascript  
Single threaded  
Non-blocking  
Asynchronous  
Concurrent  
  
2. What does it have  
Heap  
Call stack  
Callback queue  
Event Loops  
  
3. Javascript Engines V8, SpiderMonkey, ScriptCore(Nitro), Rhino, Chakra  
  
4. Heap & Call stack - Javascript Engine  
   Web APIs (or C++) - Browser (or Node)  
  
5. [loupe](http://latentflip.com/loupe)  

6. Render Queue priority over Callback queue

7. Async loop example  


Questions  
1. Who provides Event loops  
2. Where is Web API code executed  
  
  
`function foo() {`
    `console.log("FOO");`
`}`

`function bar() {`
    `console.log("BAR");`
    `foo();`
`}`

`function helloWorld() {`
    `console.log("Hello World;");`
    `bar();`
    `console.log("Hi");`
`}`

`helloWorld();`