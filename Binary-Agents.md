##Instructions:
<p>Return an English translated sentence of the passed binary string.

<br>The binary string will be space separated.
<p> For example, <b> binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111") should return "Aren't bonfires fun!?" </b>

##Solutions:
    function binaryAgent(str) {
      
  
      var wordz =[];
      wordz= str.split(" "); 
 
      for(i=0; i<wordz.length;i++) { //iterate through str
        wordz[i] = parseInt(wordz[i], 2); //converts binary to decimal
        wordz[i]= String.fromCharCode(wordz[i]); //converts decimal to letter
      }
      return wordz.join(""); //joins array of letters into a string, without commas.
  
    }


    binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111");

##Explanation:
<p> 1. Create a new array, "wordz".
<p> 2. Split the function's argument, str, into the "wordz" array using <b>wordz= str.split(" ");</b>. Each group of binary numbers will be an item.
<p> 3. Create a for loop to iterate through each item of the wordz array.
<p> 4. For each item (the binary number) in the array, convert it to a decimal using <b> wordz[i] = parseInt(wordz[i], 2);</b>
<p> 5. Then, convert the newly formed decimal number into a character by using <b>wordz[i]= String.fromCharCode(wordz[i]);</b>
<p> 6. Join the array of letters into a string(without commas) and return it by using <b> return wordz.join(""); </b>