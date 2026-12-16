### HTML List

 A `Html list` is an arranged elements ***ordered*** or ***unordered***.

### List Types:

  - undorder list 
  - order list
  - description list 

### 1.  UNORDER LIST
    
 Used to create a `bulleted list` first then change the type later.
- disc  (default)
- circle
- square

### Syntax:
```
  <orderCategory type="which-Type">
```

####    Example:
```
      <ul type = "circle">
          <li>Apple </li>
          <li>Orange </li>
          <li>Grapes </li>
      </ul>
```
***Output:***
<ul type = "circle">
    <li>Apple </li>
    <li>Orange </li>
    <li>Grapes </li>
</ul>


### 2.  ORDER LIST
    
 Used to create a `numbered list` first then change the type later.

 ***Rule***
 ```
    Numbers (type="1") || (start ="500")
    Alphabet Capital Letters (type="A")
    Alphabet Small Letters (type="a")
    Roman Capitals (type="I")
    Roman Small (type="i")
```
***Example:***
```
 <ol>
      <li>Apple </li>
      <li>Orange </li>
      <li>Grapes </li>
  </ol>
```
***output***
  <ol>
      <li>Apple </li>
      <li>Orange </li>
      <li>Grapes </li>
  </ol>


####  3.  DESCRIPTION LIST
    
```
      <dl>          --> description list
      
        <dt> </dt>  --> descript title
        <dd> </dd>  --> description data

        <dt> </dt>  --> descript title
        <dd> </dd>  --> description data

      </dl>
```