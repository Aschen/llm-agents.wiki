Welcome to the documentation for `llm-agents`.

This library aims to facilitate the development and use of LLM Agents in Node.js.

## Why another Agent library?

I find Langchain too cumbersome to use and the Agent part of the framework is not customizable at all.

Langchain Agents are based on [ReAct](https://react-lm.github.io/), a method from October 2022 that is no longer up to date with the latest capabilities of LLMs.

Moreover, all the engineering of LLM Agents is focused in the prompt, so it must be fully customizable by the end user.

# Features

This library focuses on the use of LLM Agents to solve tasks. Each Agent is therefore instantiated with a list of Actions or Instructions that it can use to complete its task.

From my experience, most of the time you simply need a way to extract structured informations from the LLM answer. This library provide the [AgentOneShot]() and the [Instruction]() classes to achieve this easily.

For more complexe usecases, the [AgentLooper]() and the [Action]() classes offer a flexible way to create iterative Agents capable of solving complexe tasks.

- Actions: serialization in the prompt, parsing in the response, and execution
- Local cache of prompts and responses for debugging and time saving
- AgentLooper for complex and iterative tasks
- AgentOneShot for extracting structured informations from LLM
- Facilitators for building prompts: instructions block, pre-built prompt engineering block, content delimiter
- Strong typing

## AgentOneShot: extract structured informations

This Agent is capable of retrieving structured information from an LLM's response.

Instructions are presented in the form of classes that must be defined in advance.

- [AgentOneShot](): agent for simple tasks that only require extracting formated content
- [Instruction](): class used to describe an expected formated result from the LLM

### Example Agent to extract and describe images from an HTML page

<details><summary>This agent is capable of extracting and describing images from the HTML of a web page. It relies on the text around the image tags to describe them.<summary/>

```ts
import { AgentOneShot, PromptTemplate, Instruction, FileCache } from 'llm-agents';

/**
 * Instruction class are serialized into a XML-like format into the prompt.*
 * This format is easier to parse and offer better performances for LLM models.
 */
export class ExtractImageInstruction extends Instruction {
  public usage =
    'use this action to extract and describe an image from the HTML. images are in the <img> tags.';

  public parameters = {
    url: 'the entire url of the image (not just relative path)',
    description:
      'use the context of the text around the image tag to describe the image',
  };
}

export class ExtractImagesAgent extends AgentOneShot<ExtractImageInstruction> {
  /**
   * The template is completly customizable.
   * It is the developer responsibility to create quality templates.
   *
   * The library offer pre-defined blocks that can be used to create templates:
   *  - Agent.promptInstructionsBlock() : agent instructions described in XML format
   *  - Agent.promptEnhancersBlock() : prompt engineering technics to improve the quality of the prompt
   */
  protected template = new PromptTemplate({
    template: `You are a scrapper bot capable of extracting images from the HTML of a page.

For each image you find, you will need to extract the URL and describe the image as best as you can.
You are extracting images from this page: {pageUrl}
    
{bodyHTMLBlock}
    
{instructionsBlock}

{promptEnhancersBlock}
`,
    inputVariables: [
      'pageUrl',
      'bodyHTMLBlock',
      'instructionsBlock',
      'promptEnhancersBlock',
    ],
  });

  private pageUrl: string;
  private bodyHTML: string;

  constructor({ pageUrl, bodyHTML }: { pageUrl: string; bodyHTML: string }) {
    super({
      // We pass our instruction class to the agent
      instructions: [new ExtractImageInstruction()],
      // initialize the cache engine for local debugging
      cacheEngine: new FileCache(),
    });

    this.pageUrl = pageUrl;
    this.bodyHTML = bodyHTML;
  }

  /**
   * This method is called by the agent to format the prompt
   * before passing it to the LLM.
   */
  protected formatPrompt(): Promise<string> {
    return this.template.format({
      pageUrl: this.pageUrl,
      bodyHTMLBlock: this.contentDelimiter({
        content: this.bodyHTML,
        name: 'HTML PAGE CONTENT',
      }),
      instructionsBlock: this.promptInstructionsBlock(),
      promptEnhancersBlock: this.promptEnhancersBlock(),
    });
  }
}
```

</details>

## AgentLooper

This Agent is capable of using a set of actions at its disposal to perform a task. Actions are classes that implement the execute method to perform an action in the real world, such as reading or writing a file.

The result of the actions is injected into the prompt to allow the Agent to know the progress of its task.

- [AgentLooper](): agent for tasks requiring to iterate on reasoning and action execution
- [Action](): class used to 

