## Identifying language scenarios
It is necessary to distinguish the main language of the scene. If the scene mainly uses Chinese, the English words in the knowledge base need to be translated into Chinese semantics, and the English words should be enclosed in parentheses.

## Text segmentation method
It is strongly recommended to use manual and placeholder methods (such as **STOP**) for text segmentation; Automatic segmentation based on the word count of text fragments can easily lead to incomplete semantics of individual segments, resulting in incomplete responses from large models.

## Fragment settings
  * Set the correct chunk size, which should not be too small or too large. It is recommended to set the value range between 300 and 500; Merge multiple small paragraphs into one large fragment.

  * It is recommended to put individual knowledge content into a separate segment, and not to divide a knowledge point into different segments.

  * If the content of a knowledge point is too much, exceeding the size of a segment, the content of that knowledge point should be summarized and extracted first and placed in a separate segment, and the detailed content should be placed separately in other segments.

  * When there are many detailed contents of the same knowledge that need to be divided into different segments, there should not be too many segments, and the total number should not exceed 5 segments.

  * A single fragment can achieve clear and unambiguous semantics, and if necessary, add a complete title to the fragment.

  * When necessary, it is necessary to summarize and summarize the entire text, chapters, and other content, forming separate fragments.

## Vector retrieval

  * According to the language scenario, use high-quality embedded vector models. Suggest using OpenAI's text embedding ada-002 (1536 dimensions, suitable for both Chinese and English) or Baidu's bge target zh (1024 dimensions).

  * When performing vector semantic retrieval in the background, 1-2 fragments are reserved for retrieval based on the maximum number of individual knowledge fragments.

  * The list of fragments after vector retrieval is sorted based on semantic similarity, so it is necessary to sort the list of fragments according to their original order in the document before throwing it to the large model.