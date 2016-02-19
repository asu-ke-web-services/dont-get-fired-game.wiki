# Agenda

* Meeting notes on wiki for last week
* Meeting notes on wiki for this week
* Review code
* Assign tags
* Redux
* Higher order functions

# Meeting Notes

http://1drv.ms/20HJ0ej Link to Meeting-Minutes-2-18-2016.doc

Review Tasks from Last Week
Review Tasks from Last Week
*       Fixing Git Branch’s
*	Review Git Pull Requests
*	JSX
* ->Adding a Variable: {this.props.varName}
* --->Ex:  {this.props.program.name}
* ->Adding On Click Event
* --->Add Before render() ” onClick() { // TODO },”
* ---><button onClick={this.onClick}></button> 
* ->Using Maps, used for looping on data. {this.props.myVar.map((var, i) => {})}
* --->Ex: {this.props.programs.map((program, i) => { return <ProgramListItem program={program} key={i} />; })}
*	Styling Will now only be done using SCSS
* ->Add SCSS File, and classes
* ->Use block __element—Modifier for naming
* --->ex: .program-list-item {  padding: 20px; }
* --->ex: .program-list-item__wrapper { border: 1px solid black; }

* ->Add Import of SCSS File to “/client/styles/main.scss”
* ->Add Classes To Elements. Note: If you think it may need style on an element add a class for it.
* --->ex: <div className="program-list-item">
*	Travis
* ->In Console Type “ NPM Test” Or “NPM Run TestOnly” to run tests before checking in.
* ->Lint – camelCase , 2 spaces
* ->Reminder no pull requests will be accepted if they do not pass Travis 
*	Reference Project
* ->https://github.com/CapsuleCat/GildGame
*	Tests
* ->Example Test Will Be posted
* ->All JSX Files need a Test
*	Learn About Redux
* ->Watch all 30 videos
* --->https://egghead.io/series/getting-started-with-redux 

Due By Next week:
	All JSX Files (For all pages)
	One Test for Each JSX File
	Watch Videos on Redux
	Pull Requests all passing Jarvis

As Always Goal is Monday, Final Due date is next meeting


# Next Meeting

•	Review Pull Requests
•	Discuss code
•	Split Up Coding Tasks
•	Testing
•	Redux
