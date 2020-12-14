Hints
Hint 1
Define a prop named date in the Calendar component as follows:

<CurrentDate date={Date()} />
Hint 2
The syntax prop.propName is used to render a prop.

Assign a prop named date in the Calendar component as follows and render it in the Calendar component, like:

const CurrentDate = (props) => {
  return (
    <div>
      <p>The current date is: {props.date}</p>
    </div>
  );
};


React: Pass an Array as Props
The last challenge demonstrated how to pass information from a parent component to a child component as props or properties. This challenge looks at how arrays can be passed as props. To pass an array to a JSX element, it must be treated as JavaScript and wrapped in curly braces.

<ParentComponent>
  <ChildComponent colors={["green", "blue", "red"]} />
</ParentComponent>
The child component then has access to the array property colors. Array methods such as join() can be used when accessing the property. const ChildComponent = (props) => <p>{props.colors.join(', ')}</p> This will join all colors array items into a comma separated string and produce: <p>green, blue, red</p> Later, we will learn about other common methods to render arrays of data in React.

There are List and ToDo components in the code editor. When rendering each List from the ToDo component, pass in a tasks property assigned to an array of to-do tasks, for example ["walk dog", "workout"]. Then access this tasks array in the List component, showing its value within the p element. Use join(", ") to display the props.tasksarray in the p element as a comma separated list. Today's list should have at least 2 tasks and tomorrow's should have at least 3 tasks.

Passed
The ToDo component should return a single outer div.

Passed
The third child of the ToDo component should be an instance of the List component.

Passed
The fifth child of the ToDo component should be an instance of the List component.

Passed
Both instances of the List component should have a property called tasks and tasks should be of type array.

Passed
The first List component representing the tasks for today should have 2 or more items.

Passed
The second List component representing the tasks for tomorrow should have 3 or more items.


const List = props => {
  return <p></p>;
};

class ToDo extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h1>To Do Lists</h1>
        <h2>Today</h2>
        <List tasks={["Walk", "Cook", "Bake"]} />
        <h2>Tomorrow</h2>
        <List tasks={["Study", "Code", "Eat"]} />
      </div>
    );
  }
}
Then, the props must be handled inside the “List” component:

const List = props => {
  return <p>{props.tasks.join(", ")}</p>;
};

// ... same as above

Passed
The List component should render the value from the tasks prop in the p tag.
class Calendar extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h3>What date is it?</h3>
        <CurrentDate date={Date()} />
      </div>
    );
  }
};
