# Variables
Variables should all be named using **camal case** like so `thisIsMyVar`. Furthermore, all variables should be declared with the **let** statement. Examples:
```javascript
let fileName      // a filename variable
```
Variable names that are context-specific (i.e. fileName that comes from the reducer) should
be **explicitly** mentioned. Going back to the fileName example, if that variable came
from the reducers, then it should be named 
```javascript
let reducerFileName = "my very long file name."
```

## Constants and State
Constants and State are special cases. Constants should be naked of context and **not** in snake case like so `var myconstant`. Action types should follow redux guidelines and be in ALLCAPS. The names for redux stores should have a **trailing ST** like so:

```javascript
export const GENERALSTATE      // the store for general State
export const CREATEPROFILE    // the store for create Profile
```

# Naming Actions and Reducers
Actions and Reducers should begin with capital letters for each new word:
```javascript
export const    GetDownloadAction = () => {...}
export const    AddSummaryAction = () => {...}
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
const mapDispatchToProps =(dispatch) => {
	return({
                ...
		upload: (file, jwtToken, nameOfFile)=>{dispatch(uploadFile(file, jwtToken, nameOfFile));},
		...
	})
}
```
exposes the name `upload` to the components props. So this pattern **enables** the handler `handleFileUpload` to call `this.props.upload` in its body. Due to the redirection it becomes important to have standardized names as to not confuse the namespace. Prop names such as this should be made in `camelCase` and should be prefixed with a "get" like so:

```javascript
const mapDispatchToProps = (dispatch) => {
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
Action helper functions should have the same naming conventions as Reducers and Actions, and have a different identifier than the parent function.  These helper functions should **actually query the server**. Then the actual Action function should handle the async and validation logic like so:
```javascript
const  CreateDispatchProfileAction = (username,
                              password_one,
                              password_two,
                              account_email_address) => {
    let url = ...
    let request = ...
    return fetch(url, request);
}

export const CreateProfileAction = (user_name,
                                    password_one,
                                    password_two,
                                    user_email) => {
	return dispatch => {
  		  CreateDispatchProfileAction(user_name, password_one, password_two, user_email)
            .then((response) => {

...
```

# Component Props
Passing a lot of stuff to child props can become really hard to read. The right way is align the Component with the first prop, then align each prop after that with its respective argument. However, if you have more than 5 props to pass into a component, use the {...props} notation for non-class objects and {...this.props} for 
class objects. 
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