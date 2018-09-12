# Testing

Testing application infrastructure and underlying UI components is crucial to maintaining a reliable application. 

### UI Kit

The UI collection of web components is authored through Stencil, which is a JSX based solution for creating web components. The underlying testbed is Jest, a testing framework developed by Facebook. 

- Beginners: [Getting Started with Jest](https://jestjs.io/docs/en/getting-started)

To test the UI collection of web components, run the following command from the root of your project directory:
```
npm run test:ui
```

For continuous watched tests, run the same command with the `:watch` postfix. 
```
npm run test:ui:watch
```