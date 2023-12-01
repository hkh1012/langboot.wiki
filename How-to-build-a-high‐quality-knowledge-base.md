Having high-quality knowledge documents is crucial when constructing an intelligent question answering system based on a local knowledge base using the Big Prophecy model. So what kind of knowledge document can be considered a high-quality knowledge document? I believe that a high-quality document library should have the following characteristics: easy retrieval, clear semantics, comprehensive content, combined total score, concise and efficient, etc.

So when building a knowledge base document, we can build it from the following aspects.

## Identifying language scenarios

* Distinguish the main language used in the scene. If the scene mainly uses Chinese, English words in the knowledge base need to be translated into Chinese semantics, and English words should be enclosed in parentheses.

* After distinguishing the main languages used in the scene, use a vector embedding model suitable for that language. It is recommended to use high-quality and high-dimensional embedding vector models, so that a vector fragment can accommodate more features. It is recommended to use OpenAI's `text- embedding-ada-002` (1536 dimensions, suitable for English and Chinese), or Baidu's `bge-target-zh` (1024 dimensions, suitable for Chinese).

## Text segmentation method

* It is strongly recommended to use manual and placeholder methods (such as`<STOP>`) for text segmentation; Automatic segmentation based on the number of words in text fragments can easily lead to incomplete semantics of individual fragments, resulting in incomplete responses from large models.

## Fragment settings

* Set the correct chunk size, which should not be too small or too large. It is recommended to set the value range between 300 and 500 words; Merge multiple small paragraphs into one large fragment while maintaining semantic consistency.

* It is recommended to put individual knowledge content into a separate segment, and not to divide a knowledge point into different segments.

* If the content of a knowledge point is too much, exceeding the size of a segment, the content of that knowledge point should be summarized and extracted first and placed in a separate segment, and the detailed content should be placed separately in other segments.

* When there are many detailed contents of the same knowledge that need to be divided into different segments, there should not be too many segments, and the total number should not exceed 5 (experience value) segments.

* A single fragment can achieve clear and unambiguous semantics, and if necessary, add a complete title to the fragment.

* When necessary, it is necessary to summarize and summarize the entire text, chapters, and other content, forming separate fragments.

## Vector retrieval

* When performing vector semantic retrieval in the background, 1-2 additional fragments are reserved for retrieval based on the maximum number of individual knowledge fragments, so as to make the results of semantic similarity retrieval more complete.

* The list of fragments after vector retrieval is sorted based on semantic similarity, so it is necessary to sort the list of fragments according to their original order in the document before throwing it to the large model.

## Prompt engineering

* Write appropriate prompt words according to the requirements of the scene. In scenarios with high accuracy requirements, it is recommended to add prompts to inform the Big Prophet model of the content of the context obtained after referencing vector retrieval, and not to rely on it.

* If there are requirements for the format and other information of the output results, it is recommended to add examples in the context information to inform the large model of the output format.

* When searching through local knowledge bases, accuracy is often required in most scenarios, so it is recommended to lower the temperature value to reduce the randomness of the answer content of the big oracle model.