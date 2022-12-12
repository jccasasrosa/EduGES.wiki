`import React from 'react';`
`import { View, Text, Image } from 'react-native';`

`const num = [1,2,3,4,5]`
`const Lista = num.map((n) => `
      `<ul>{n}</ul>`
`);`

`const vista = () => {`
  `return (`
    `<View>`
      `<Text>Lista de Elementos</Text>`
      `<Text>{Lista}</Text>`
    `</View>`
  `);`
`};`

`export default vista;`