# AgentOneShot : Structured Information Extraction

This family of Agents is used to extract structured information from the response of an LLM.

The first step is to define the information formatting instructions that the LLM will be able to use.

## Instructions definition

The structure of the information is defined by creating instructions.

_In the Agent terminology, `Instruction` and `Action` are available actions for an Agent to achieve it's task. They are used to force the LLM's answer format._

Each instruction must inherit from the Instruction class and describe the following information:

- usage: explain to the LLM how and when it should use this instruction.
- parameters: list the parameters the LLM can use to store structured information.
- format: `multiline` or `singleline`.

The instructions will be serialized into an XML format to be then added to the Agent's prompt.

**Example:**

```ts
import { Instruction } from 'llm-agents';

export class TellJokeInstruction extends Instruction {
  public usage = 'tell a joke';

  public parameters = {
    joke: 'the joke',
  };
}
```

### Instruction formating

This instruction will be formated like this in the prompt:

```xml
Use this action to: tell a joke
<Action name="TellJoke">
  <Parameter name="joke">
    // the joke
  </Parameter>
</Action>
```

If you use the `singleline` format, it will take less space in the prompt but it may cause error in case where the LLM would like to answer with multiple lines (e.g. the code of a function)

```xml
Use this action to: tell a joke
<Action name="TellJoke" parameter:joke="the joke" />
```

### Usage in the Agent

Finally, the Agent must be instantiated by passing it's Instruction list in the `super` constructor.

```ts
import { AgentOneShot, Instruction } from 'llm-agents';

export class TellJokeInstruction extends Instruction {
  public usage = 'tell a joke';

  public parameters = {
    joke: 'the joke',
  };
}

export class JokeAgent extends AgentOneShot<TellJokeInstruction> {
  // ...

  constructor() {
    super({ instructions: [new TellJokeInstruction()] });
  }
}
```

Let's see the rest of the Agent definition now!

## Agent definition

The Agent is a class extending the base `AgentOneShot` class.

The main responsibility of the developer is to provide a prompt template and the `formatPrompt` method.

### Prompt Template

The prompt template must be defined as a protected property of the Agent class. It's an instance of a [PromptTemplate](https://js.langchain.com/docs/modules/model_io/prompts/prompt_templates/) from Langchain.

It's a string where it's possible to render variable by using the bracket notation: `{someVariable}`.

Each variable must be declared in the prompt template `inputVariables` property.

The prompt template must also include the actions/instructions descriptions so the LLM can format it's answer in the appropriate way.

The description can be retrieved by using the `Agent.promptActionsBlock` method.

```ts
import { AgentOneShot, PromptTemplate } from 'llm-agents';

export class JokeAgent extends AgentOneShot {
  protected template = new PromptTemplate({
    template: `Tell me a good joke about {subject}

{promptActionsBlock}
`,
    inputVariables: ['subject', 'promptActionsBlock'],
  });

  // ...
}
```

Then the `formatPrompt` method must be declared to render the prompt with it's variables:

```ts
import { AgentOneShot, PromptTemplate } from 'llm-agents';

export class JokeAgent extends AgentOneShot {
  // ...

  protected formatPrompt(): Promise<string> {
    return this.template.format({
      subject: 'french people always protesting',
      promptActionsBlock: this.promptActionsBlock(),
    });
  }
}
```

### Run the Agent

Finally the Agent can be run with the `run` method.

This method will return an array of `LLMAnswer` which corresponds to one of the agent instruction.

Instruction classes provides utility methods to extract corresponding instructions from the results of the `run` method.

```ts
import { AgentOneShot, Instruction, PromptTemplate } from 'llm-agents';

export class TellJokeInstruction extends Instruction {
  public usage = 'tell a joke';

  public parameters = {
    joke: 'the joke',
  };
}

export class JokeAgent extends AgentOneShot<TellJokeInstruction> {
  protected template = new PromptTemplate({
    template: `Tell me a good joke about {subject}

{promptActionsBlock}
`,
    inputVariables: ['subject', 'promptActionsBlock'],
  });

  constructor() {
    super({ instructions: [new TellJokeInstruction()] });
  }

  protected formatPrompt(): Promise<string> {
    return this.template.format({
      subject: 'french people always protesting',
      promptActionsBlock: this.promptActionsBlock(),
    });
  }
}

const agent = new JokeAgent();

const results = await agent.run();

// returns the first TellJokeInstruction or null
const joke = TellJokeInstruction.find(results);

console.log(joke?.parameters.joke);

// Why do French people only eat one egg for breakfast? Because one egg is un œuf (enough)—and
// if it's not, they'll stage a protest!
```

## Prompt Engineering

A good way to structure a prompt is to think of it as different blocks:

- instruction blocks: where you explain to the LLM how to achieve the task you assigned him
- actions block: where you list available instructions/actions to answer
- information blocks: where you give external informations to the LLM (e.g. web page content)

Example on this page will be demonstrated only with defining the `template` property and the `formatPrompt` function.

### Instruction block

The instruction block is the responsability of the developer to provide.

It should explain to the agent it's task and how to solve it:

```ts
export class ExtractImagesAgent extends AgentOneShot {
  protected template = new PromptTemplate({
    // Template contains only the instruction block
    template: `You are a scrapper bot capable of extracting images from the HTML of a page.

For each image you find, you will need to extract the URL and describe the image as best as you can.
Use the text context around the images <img> tags to describe the image.
`,
    inputVariables: [],
  });

  protected formatPrompt(): Promise<string> {
    return this.template.format({});
  }
}
```

Those blocks are usually written as-is inside the prompt template.

### Information block

The information block is the responsability of the developer to provide.

```ts
export class ExtractImagesAgent extends AgentOneShot {
  protected template = new PromptTemplate({
    // Template contains only the information block
    template: `
Here is the page body html:
{bodyHtml}
`,
    inputVariables: ['bodyHtml'],
  });

  protected formatPrompt(): Promise<string> {
    return this.template.format({
      bodyHtml: bodyHtml, // string containing the body html here,
    });
  }
}
```

Those blocks are usualy rendered by the template engine and provided as string variable.

You can use the `Agent.contentDelimiter` method to wrap the information and improve LLM performances.

### Actions block

The actions block contains the list of the available actions for the Agent.

The LLM will use only those actions in it's answer, allowing the library to effectively parse the answer.

It's advised to add the actions block as-is by using the `Agent.promptActionsBlock` method.

```ts
export class ExtractImagesAgent extends AgentOneShot {
  protected template = new PromptTemplate({
    // Template contains only the actions block
    template: `
{actionsBlock}
`,
    inputVariables: ['actionsBlock'],
  });

  protected formatPrompt(): Promise<string> {
    return this.template.format({
      actionsBlock: this.promptActionsBlock(),
    });
  }
}
```

### Prompt enhancers block

The library allow to use well known prompt enhancement methods.

For now only [emotional prompting](https://arxiv.org/pdf/2307.11760.pdf) is available in those enhancers.

This block is usually added as-is at the end of the prompt.

```ts
export class ExtractImagesAgent extends AgentOneShot {
  protected template = new PromptTemplate({
    // Template contains only the prompt enhancers block
    template: `
{promptEnhancersBlock}
`,
    inputVariables: ['promptEnhancersBlock'],
  });

  protected formatPrompt(): Promise<string> {
    return this.template.format({
      promptEnhancersBlock: this.promptEnhancersBlock(),
    });
  }
}
```
