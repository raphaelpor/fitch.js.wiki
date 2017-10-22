Fitch.js comes with a method called `init`, which receives a object with an default configuration and a request interceptor for all requests.

## **init({ config, interceptor })**
### Params
- **Object**
  - Type: `object`
  - *Required*
    - **config**
      - Type: `object`
    - **interceptor**
      - Type: `function`

```js
const fetchWrapper = fitch.init({
  config: { raw: true },
  interceptor: response => response.json(),
});

fetchWrapper.get(baseUrl).then(data =>
  console.log('GET with interceptor\t>>>', data)
);
```