In German keyboard layout characters **^** and **`** are located on [dead keys](https://en.wikipedia.org/wiki/Dead_key). To print these characters from your payloads, they have to be doubled or followed by space. The result of the payload:

<code>STRING MasterCard regex: ^(?:5[1-5][0-9]{2}|222[1-9]|22[3-9][0-9]|2[3-6][0-9]{2}|27[01][0-9]|2720)[0-9]{12}$</code>

would be:  

<code>MasterCard regex: ⁽?:5[1-5][0-9]{2}|222[1-9]|22[3-9][0-9]|2[3-6][0-9]{2}|27[01][0-9]|2720)[0-9]{12}$</code>

To get proper result, caret character must be written twice:

<code>STRING MasterCard regex: ^^(?:5[1-5][0-9]{2}|222[1-9]|22[3-9][0-9]|2[3-6][0-9]{2}|27[01][0-9]|2720)[0-9]{12}$</code>

result:

<code>MasterCard regex: ^(?:5[1-5][0-9]{2}|222[1-9]|22[3-9][0-9]|2[3-6][0-9]{2}|27[01][0-9]|2720)[0-9]{12}$</code>
