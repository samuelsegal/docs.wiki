## Box Object Model
The height /width of an element and the space around it - using border margin and padding properties. Use this to effect the positioning of a single element.

## Flex Box
How some number of sibling elements get laid out inside a parent. Use this to position multiple elements with a common parent
#### Parent
* ```flexDirection: 'row' || 'column' || row-reverse' || 'column-reverse'```
* ```alignItems: 'flex-start'...```
* ```justifyContent: 'space-between... just autocomplete and see'```
#### Children
* alignSelf

## Position
How a single element gets laid out inside a parent. Use this to override Box Object Model + Flex Box
* ```position: absolute``` - ignores all other siblings while following some of the flex rules.
* ```position: relative``` - normal behavior, all siblings are considered and work in harmony korine
All the above is demonstrated in this [react native demo](https://github.com/samuelsegal/react-native-course/blob/master/src/screens/BoxScreen.js)