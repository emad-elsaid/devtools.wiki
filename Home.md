# Creating a new Tool step by step

throughout this tutorial i'll explain how to create  new tool for number conversion between various number systems (binary, decimal, octal, hexadecimal, base64), tool specs specified in this issue https://github.com/blazeeboy/devtools/issues/3

first you need to create a route that leads to a new tool 
```bash
$ ember g route numberSystemsCalculator
```
you should see output similar to 
```bash
version: 1.13.6
installing route
  create app/routes/number-systems-calculator.js
  create app/templates/number-systems-calculator.hbs
updating router
  add route numberSystemsCalculator
installing route-test
  create tests/unit/routes/number-systems-calculator-test.js
```
this command generated the route, a template and a test file.

we'll next generate a controller to let it contain our logic (conversion methods between number bases), you should use the same exact name of your router, this will make ember knows that this controller is for the router we generated before.
```bash
ember g controller numberSystemsCalculator
```
the expected output is as follows 
```bash
version: 1.13.6
installing controller
  create app/controllers/number-systems-calculator.js
installing controller-test
  create tests/unit/controllers/number-systems-calculator-test.js
```

now open you should fire up `ember server` and open `localhost:3000` in your browser to see your new tool in side bar, click it and you should see the right side of the page changed into white empty space, this is because we still didn't fill our template with any html yet, shall we do it?

open `app/templates/number-systems-calculator.hbs` it's an HTMLBars template, if you're not familiar with this type of files you can read about it from [here](http://handlebarsjs.com/).
now we should add an input field for each number system we'll support, replace the file contents with the following.
```html
<h3>
  Number Systems Calculator
  <small>By <a href="https://github.com/blazeeboy" target="_blank">Emad Elsaid</a></small>
</h3>

<label>Binary</label>
{{input value=binary}}

<label>Octal</label>
{{input value=octal}}

<label>Decimal</label>
{{input value=decimal}}

<label>HexaDecimal</label>
{{input value=hexadecimal}}

<label>Base64 String</label>
{{input value=base64}}
```

after saving your file you should see the browser auto refreshing as ember-cli projects includes a live reload feature, your browser should display a 5 sets of labels with text field after, it each input field value is  associated with a variable in this format `value=hexadecimal`, `hexadecimal` is a variable lives in the controller, it lives as long as the controller is alive, when you switch to another tool this controller will be destroyed along with the contained variables.

now we'll need to observe binary field value and convert it to all other values, the logic we need should be included in the controller we just created couple lines ago :D

open up `app/controllers/number-systems-calculator.js` you'll find an empty ember controller, all our logic should reside inside this controller class.

we should create method that listens to binary value and convert the value and set it to all other fields.
```javascript
  binaryChanged: function(){
    var bin = this.get('binary');
    var dec = parseInt(bin, 2);
    this.set('octal', dec.toString(8));
    this.set('decimal', dec.toString(10));
    this.set('hexadecimal', dec.toString(16));
  }.observes('binary')
```

there is some limitation to the `toString` method in javascript as its maximum radix is 36, we'll use the solution proposed by jahooma [here](http://stackoverflow.com/a/27696695/458436)
your controller should look like that after incorporating jahooma solution.
```javascript
import Ember from 'ember';

export default Ember.Controller.extend({
  binaryChanged: function(){
    var bin = this.get('binary');
    var dec = parseInt(bin, 2);
    this.set('octal', dec.toString(8));
    this.set('decimal', dec.toString(10));
    this.set('hexadecimal', dec.toString(16));
    this.set('base64', this.Base64().fromInt(dec));
  }.observes('binary'),

  Base64: function () {
    var digitsStr =
    //   0       8       16      24      32      40      48      56     63
    //   v       v       v       v       v       v       v       v      v
        "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz+-";
    var digits = digitsStr.split('');
    var digitsMap = {};
    for (var i = 0; i < digits.length; i++) {
        digitsMap[digits[i]] = i;
    }
    return {
        fromInt: function(int32) {
            var result = '';
            while (true) {
                result = digits[int32 & 0x3f] + result;
                int32 >>>= 6;
                if (int32 === 0){break;}
            }
            return result;
        },
        toInt: function(digitsStr) {
            var result = 0;
            var digits = digitsStr.split('');
            for (var i = 0; i < digits.length; i++) {
                result = (result << 6) + digitsMap[digits[i]];
            }
            return result;
        }
    };
  }
});
```
now your calculator works, if you changed the binary field everything will be calculated like magic :D

if you tried to change any other field your calculator won't change anything, as we didn't listen on any other field other that the binary one.

now we'll need to listen on all other fields and set the binary value according to it, when we change the binary field it will trigger the first method and change the other values like a chain reaction.
your controller should look like that.

```javascript
import Ember from 'ember';

export default Ember.Controller.extend({
  binaryChanged: function(){
    var bin = this.get('binary');
    var dec = parseInt(bin, 2);
    this.set('octal', dec.toString(8));
    this.set('decimal', dec.toString(10));
    this.set('hexadecimal', dec.toString(16));
    this.set('base64', this.Base64().fromInt(dec));
  }.observes('binary'),

  octalChanged: function(){
    var dec = parseInt(this.get('octal'), 8);
    this.set('binary', dec.toString(2) );
  }.observes('octal'),

  decimalChanged: function(){
    var dec = parseInt(this.get('decimal'), 10);
    this.set('binary', dec.toString(2) );
  }.observes('decimal'),

  hexadecimalChanged: function(){
    var dec = parseInt(this.get('hexadecimal'), 16);
    this.set('binary', dec.toString(2) );
  }.observes('hexadecimal'),

  base64Changed: function(){
    var dec = this.Base64().toInt(this.get('base64'));
    this.set('binary', dec.toString(2) );
  }.observes('base64'),

  Base64: function () {
    var digitsStr =
    //   0       8       16      24      32      40      48      56     63
    //   v       v       v       v       v       v       v       v      v
        "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz+-";
    var digits = digitsStr.split('');
    var digitsMap = {};
    for (var i = 0; i < digits.length; i++) {
        digitsMap[digits[i]] = i;
    }
    return {
        fromInt: function(int32) {
            var result = '';
            while (true) {
                result = digits[int32 & 0x3f] + result;
                int32 >>>= 6;
                if (int32 === 0){break;}
            }
            return result;
        },
        toInt: function(digitsStr) {
            var result = 0;
            var digits = digitsStr.split('');
            for (var i = 0; i < digits.length; i++) {
                result = (result << 6) + digitsMap[digits[i]];
            }
            return result;
        }
    };
  }
});
```

and that is it, your tool is ready to be committed and pushed to your repository, after pushing don't forget to send me a pull request to me to merge your awesome feature to our central app.

you can see this tool final result from here : http://www.blazeboy.me/devtools/#/numberSystemsCalculator

Happy Coding.