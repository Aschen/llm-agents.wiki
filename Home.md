Welcome to the documentation for `llm-agents`.

This library aims to facilitate the development and use of LLM Agents in Node.js.

## Why another Agent library?

I find Langchain too cumbersome to use and the Agent part of the framework is not customizable at all.

Langchain Agents are based on [ReAct](https://react-lm.github.io/), a method from October 2022 that is no longer up to date with the latest capabilities of LLMs.

Moreover, all the engineering of LLM Agents is focused in the prompt, so it must be fully customizable by the end user.

# Features

This library focuses on the use of LLM Agents to solve tasks. Each Agent is therefore instantiated with a list of Actions or Instructions that it can use to complete its task.

Actions and Instructions are designed to extract structured data from LLM responses.

    - Actions: serialization in the prompt, parsing in the response, and execution
    - Local cache of prompts and responses for debugging and time saving
    - AgentLooper for complex and iterative tasks
    - AgentOneShot for simple tasks
    - Facilitators for building prompts: instructions block, pre-built prompt engineering block, content delimiter
    - Strong typing

# Example with a simple task

This agent is capable of extracting and describing images from the HTML of a web page. It relies on the text around the image tags to describe them.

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

