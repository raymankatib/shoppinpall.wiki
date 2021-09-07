Micro-frontends are small applications mostly divided by subdomain or functionality working together to deliver a larger application.

Best on my research I found different Ways To Implement Micro-Frontends With React like

1. Webpack Module Federation
2. Iframes
3 .Through NGINX
4. Web Components
5. React Component Library

In this app I think the best approach is to follow React Component Library way:

Witch basically means each Micro-Frontend can be a React library that can be pushed as a node module into some private repository, then we pull that repo where ever we need with lazy loading or dynamic imports.

here is a digram on how we can split this project:

https://drive.google.com/file/d/1Upkm062g6UtwYukFR_GBuof2B8z_FYPv/view

Here is a code example on how we can import it 


`import Customers from 'Customers'`

`export const App = () => {`
    `return(`
        `<div className="header">`
            `<Customer />`
        `</div>`
    `)`
`}`