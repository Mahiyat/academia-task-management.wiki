
# Author
***
Taufiq Islam, Abrar Hameem

# Introduction
***
Storybook is an open-source tool used to build and organize UI components in isolation. It allows developers to work on their components independently without having to worry about app dependencies. This enhances the development process by enabling better testing, documentation, and collaboration. Storybook supports frameworks like React, Vue, Angular, and more.

With Storybook, we can:

- Build components in isolation.
- Document components interactively.
- Test the appearance and behavior of components.

It's highly beneficial in projects with multiple components and for teams working on large-scale applications.


# Installation
***
### Prerequisites:
- Node.js and npm/yarn installed.
- Basic knowledge of JavaScript or TypeScript.

### Step-by-Step Installation for React:
1. Create a React Project:
    ```bash
    npx create-react-app my-storybook-app
    cd my-storybook-app
    ```
2. Install Storybook:
    ```bash
    npx storybook init
    ```
3. Start Storybook: 
    ```bash
    npm run storybook
    ```
    Storybook will open a new browser window at http://localhost:6006/ where we can view and develop components.

# Usage
***
Storybook works by rendering stories for each component. A "story" is a representation of a component's visual state with different sets of inputs.

1. **Create a Button Component:** Create a basic React button component in `src/components/Button.js`:
    ```javascript
    import React from 'react';

    const Button = ({ label, onClick }) => {
        return (
            <button onClick={onClick}>
            {label}
            </button>
        );
    };

    export default Button;
    ```
2. **Create a Story for the Button Component:** Create a story file in `src/components/Button.stories.js`:
    ```javascript
    import React from 'react';
    import Button from './Button';

    export default {
        title: 'Example/Button',  
        component: Button,

    };

    const Template = (args) => <Button {...args} />;

    export const Primary = Template.bind({});
        Primary.args = {
        label: 'Click Me',
    };

    export const Secondary = Template.bind({});
        Secondary.args = {
        label: 'Secondary Button',
    };
    ```
3. **Run Storybook:** Now, when we run `npm run storybook`, the Button component and its stories will appear in the Storybook UI. `tags: ['autodocs'],` in `Button.stories.js` will automatically generate a documentation file for `Button.jsx` in storybook.
[[assets/storybook.png]]