## Bagaimana mengubah angka dalam bentuk string ke number?

Caranya:

```js
const strBilangan = "100"
const numBilangan = Number(strBilangan)
console.log(strBilangan)
// output: "100"

console.log(numBilangan)
// output: 100
```

## Bagaimana mengubah string menjadi array jika dibatasi tanda **;**

Caranya:

```js
const text = "Anto;Anita;Zeus;Santi"
const textArray = text.split(";")
console.log(textArray)
// output: ["Anto", "Anita", "Zeus", "Santi"]
```