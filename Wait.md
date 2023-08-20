## Implicit Wait
```js
await this.driver.manage().setTimeouts({ implicit: 20000 }); 
console.log(await this.driver.manage().getTimeouts());
```