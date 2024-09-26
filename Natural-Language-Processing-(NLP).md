## Purpose
Interface with a 3rd party NLP provider. 

## Organization
Child objects of RideSystemsVH prefab:
* ChatGPTSystem
* AWSPollyTextToSpeechSystem
* AWSLexSystem
* AnthropicSystem

## Approach
RIDE provides an INLPSystem interface that can be implemented for various NLP providers. Typically the user provides input through speech or text, and the text is sent to a cloud service which provides a response. The VH Sandbox technical demo implements OpenAI’s ChatGPT4 in OpenAIGPT4System.cs, with the following core functionality:
* NlpUnity: supporting clase that keeps track of previous responses
* SystemInit(): initialize and gather cloud service information from RIDE config system
* Request(): send REST request, process response, invoke callback

RIDE itself contains additional implementations that could be used, including Anthropic Claude and AWS Lex. For more information, see:
* https://ride.ict.usc.edu/support/documentation/examples/nlp-service-comparison/ 
* https://ride.ict.usc.edu/support/documentation/examples/large-language-model-comparison/ 

## Limitations
Requires a 3rd party NLP service and account (e.g., ChatGPT)
Note that any API keys are provided for demonstration purposes only; please replace with custom keys for any other purposes. See https://ride.ict.usc.edu/support/documentation/config-file/ for details.

## Known Issues
N/A