# Variables
Variables should all be named using **snake case** like so `this_is_my_var`. Furthermore variables should hold their context in **the prefix of the snake case**. Examples:
```javascript
var a_file_name       // a filename variable in the actions module
var r_file_name       // a filename variable in the reducers
var c_foo            // a foo variable in the controller
var p_foo            // a foo variable in the presenter
var st_is_registered // a boolean variable in the store that determines registration
```

## Constants and State
Constants and State are special cases. Constants should be naked of context and **not** in snake case like so `var myconstant`. Action types should follow redux guidelines and be in ALLCAPS. The names for redux stores should have a **trailing ST** like so:

```javascript
export const generalST      // the store for general State
export const createProfileST // the store for create Profile
```

# Naming Actions
Actions should be named in `camelCase` and suffixed with "Action" like so:
```javascript
export function getDownloadAction
export function addSummaryAction
export function uploadFileAction
```

# Reducers
Reducers, like actions should be in `camelCase`, because their names are hidden by multiple layers of redirection can have longer names, because of this all reducers **have a trailing "Reducer"** suffix like so:
```javascript
export default function generalSTReducer
export default function userProfileSTReducer
export default function isLoadingReducer
```

# Controller component handler functions
A common pattern in react/redux is to define handler functions that wrap around component props and are then passed into a child component like so:
```javascript
// handler function
handleClick = (fileObj) => {
	let nameOfFile = fileObj.fileList[0].name;
	this.props.upload(fileObj.base64, this.state.token, nameOfFile);
}
...
// passing the handler into the AppToBar presenter component
<AppTopBar  uploadFile={this.handleClick} ... /> 
```

These handler functions should be in `camelCase` and are **prefixed** with "handle", they should also describe **what they do**, not **what they are**. Under this style this the previous snippet should look like this:
```javascript
// handler function
handleFileUpload = (fileObj) => {
	let name_of_file = fileObj.fileList[0].name;
	this.props.upload(fileObj.base64, this.state.token, name_of_file);
}
...
// passing the handler into the AppTopBar presenter component
<AppTopBar  uploadFile={this.handleFileUpload} ... /> 
```

# Prop names
A ubiquitous pattern in redux is to use the function `mapDispatchToProps` to inject the dispatch-action call into the parent component props. For example, in the previous snippet this piece of code:

```javascript
function mapDispatchToProps(dispatch){
	return({
                ...
		upload: (file, jwtToken, nameOfFile)=>{dispatch(uploadFile(file, jwtToken, nameOfFile));},
		...
	})
}
```
exposes the name `upload` to the components props. So this pattern **enables** the handler `handleFileUpload` to call `this.props.upload` in its body. Due to the redirection it becomes important to have standardized names as to not confuse the namespace. Prop names such as this should be made in `camelCase` and should be prefixed with a "get" like so:

```javascript
function mapDispatchToProps(dispatch){
	return({
		getFiles: (jwtToken)=>{dispatch(getAllFiles(jwtToken));},
		getPDF: (fileName, jwtToken)=>{dispatch(downloadPDF(jwtToken, fileName));},
		getUpload: (file, jwtToken, nameOfFile)=>{dispatch(uploadFile(file, jwtToken, nameOfFile));},
		getAddSum: (jwtToken, summary, section, nameOfFile)=>{dispatch(addSummaries(jwtToken,summary, section, nameOfFile))}
	})
}
```

and then these can be called in their handler functions like so:

```javascript
...
handleGetPDF = () => {
        let file_name = this.props.files[1].FILES.fileName
        this.props.getPDF(file_name, this.state.token)
    }
...
handleClick = (fileObj) => {
	let name_of_file = fileObj.fileList[0].name;
	this.props.getUpload(fileObj.base64, this.state.token, name_of_file);
}
...
```

# Action helper functions
Action helper functions should have a leading underscore and copy the Action name exactly. These helper functions should **actually query the server**. Then the actual Action function should handle the async and validation logic like so:
```javascript
function _createProfileAction(username,
                              password_one,
                              password_two,
                              account_email_address) {
    let url = ...
    let request = ...
    return fetch(url, request);
}

export function createProfileAction(user_name,
                                    password_one,
                                    password_two,
                                    user_email) {
	return dispatch => {
  		  _createProfile(user_name, password_one, password_two, user_email)
            .then((response) => {

...
```

# Component Props
Passing a lot of stuff to child props can become really hard to read. The right way is align the Component with the first prop, then align each prop after that with its respective argument. Furthermore add a blank line after every component to highlight the block of component code. Lastly, the end tag should be on a new line, aligned with the opening component tag. Here is an example:
```javascript
// Bad
return(
	<div>
                // Props after the first one should be on new lines, the first one stays with its Component tag
		<ErrSnack message={this.state.message} openDialog={this.state.opWindow} />

                // The end tag should be on a newline to highlight the closing of the code block
		<AppTopBar uploadFile={this.handleClick} loading={false} loggedIn={true} disable={false}/> 
		<GridCardView 
		arrayOfData = {this.state.fileData} 
		cardDia={this.openCardDialog} 
		isOpenSum={this.state.isOpenSum}
		closeDia={this.closeCardDialog}
		sectionFunc={this.getSectionOfSum}
		summaryFunc={this.getSumm}
		submitNewSummary={this.handleAddSummary}
		/>	
</div>

// good
return(
	<div>
		<ErrSnack message    = {this.state.message}
                          openDialog = {this.state.opWindow}
                />

		<AppTopBar uploadFileAction = {this.handleClick}
                           loading          = {false}
                           loggedIn         = {true}
                           disable          = {false}
                />

		<GridCardView arrayOfData      = {this.state.fileData} 
			      cardDia          = {this.openCardDialog} 
			      isOpenSum        = {this.state.isOpenSum}
			      closeDia         = {this.closeCardDialog}
			      sectionFunc      = {this.getSectionOfSum}
			      summaryFunc      = {this.getSumm}
			      submitNewSummary = {this.handleAddSummary}
                              getPDF           = {this.handleGetPDF}
		/>	
	</div>

```

# Summary
- variables are all lower case in `snake_case`, are pre-prended with a flag descriptor of their context
- functions are in `camelCase`
- Actions and Reducers follow function guidelines and are suffixed with what they are e.g. `fooAction` `fooReducer`
- The Redux Store is special and is `camelCase` and suffixed with `ST` like: `generalST`
- Handler functions follow function guidelines and are **prefixed** with "handle"
- prop names in a component follow function guidelines and are **prefixed** with "get"
- Action helper are where the backend is queried, and should copy the corresponding action name exactly but with a leading underscore