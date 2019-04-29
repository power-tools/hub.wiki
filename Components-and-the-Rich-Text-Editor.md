# Introducing Components

As PowerTools is built using the React Framework I decided that a natural next step was to start adopting one of it's fundamental structures: the component.

As per <https://reactjs.org/docs/components-and-props.html>:

> Components let you split the UI into independent, reusable pieces, and think about each piece in isolation

Why I think this works great in the PowerTools world is because the community can create small, reusable, ui components that can be used to create larger PowerTools Solutions.  To get the ball rolling, I've created (and will continue to create) an example component called the richtext editor.  Depending on the portability of a given component, the goal is also to have these components live in npm so that they can be added to a PowerTools solution using the command line.

**Update: There is now an npm package called pt-components to use in your solution:**

```bash
$ yarn add pt-components
```

## The Rich Text Editor

This component was built out of a functional need for an upcoming PowerTools solution that will provide a means of building Training content in Dynamics leveraging OOTB training functionality for non-technical resources.

The underlying functionality is dead simple and was implemented as such:

1. A new PowerTools Create React app was made by typing in a console: ```yarn create react-app richtext-editor --scripts-version pt-react-scripts --typescript   ```
2. The boiler plate code was removed from App.tsx
3. React-Quill was added by typing this in the terminal: ```yarn add react-quill```
4. App.tsx changed to this:
```TypeScriptReact
import React, { useState } from 'react';
import ReactQuill from 'react-quill';
import './App.css';
import 'react-quill/dist/quill.snow.css';

const App: React.FC = () => {
  const [text, setText] = useState('');

  return (
    <ReactQuill value={text}
                  onChange={setText} />
  );
}

export default App;
```

Upon building and deploying the code you get a simple richtext editor in Dynamics 365 that allows you to handle the text in a flexible event-driven manner:

[[/images/richtexteditor.png]]

It can be viewed and extracted to your own solution via the latest PowerTools Solution and/or directly from source control.  I didn't feel that this component was meant for npm as it is a direct port of ReactQuill.