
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

4. **Add jsdoc in storybook:** We can also add Jsdoc comments in storybook. We can add the comments before the component function and it will show in the browser.
    ```javascript
    import React from 'react';

    /**
    * This is a button
    */

    const Button = ({ label, onClick }) => {
        return (
            <button onClick={onClick}>
            {label}
            </button>
        );
    };

    export default Button;
    ```
[[assets/storybook2.png]]


# Advantages and Disadvantages of Storybook
***
## Advantages:
1. **Build Components Separately**: Storybook lets you develop and test each part (component) of your app on its own, without worrying about the whole app. This makes it easier to spot issues.

2. **Interactive Documentation**: Instead of reading static documentation, Storybook lets you see and play with components live. You can change their settings (props) and see how they behave instantly.

3. **Better Teamwork**: Designers and developers can collaborate more easily because everyone can see how components work visually.

4. **Test Components Easily**: You can check how your components look and behave in different scenarios without having to start the whole app.

5. **Instant Feedback**: When you make changes to your components, Storybook updates in real time, showing you the changes immediately.

6. **Lots of Add-ons**: You can add features like performance testing or accessibility checks directly in Storybook, which saves time.

## Disadvantages:

1. **Takes Time to Set Up**: Setting up Storybook can be a bit tricky and time-consuming at first.

2. **More Work to Keep It Updated**: As your project grows, you’ll need to spend time making sure the components in Storybook stay up-to-date with your app.

3. **Can Slow Down**: If you have a lot of components, Storybook might use more memory and processing power, making it slower.

4. **Works Separately from the App**: Building components separately in Storybook sometimes means you might miss how they work together in the full app.

5. **Overkill for Small Projects**: If your project is small, Storybook might be more effort than it’s worth.




