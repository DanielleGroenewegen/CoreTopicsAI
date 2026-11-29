# Code for assignment LLM for human-artificial agent interaction for the course Core Topics AI. 

The full code, including the demonstration as it was shown during the presentation during class, can be found in CoreTopicAI.ipynb. The files prompt_1_with_results.ipynb and prompt_2_with_results.ipynb contain the results of the models (accuracy scores and confusion matrices) when the models were prompted with prompt 1 and prompt 2, respectively. The confusion matrices can also be found as .png files. 

Audio Flamingo 3 is a fully open-source large audio-language model (LALM) by NVIDIA that achieves state-of-the-art performance on audio reasoning and understanding for sound, music and speech [Goel et al., 2025]. This LALM takes a bimodal input of both text and audio, and can be utilized as an intermediary step that performs speech emotion recognition in mental healthcare virtual agents as demonstrated in [Woo et al., 2024]. They developed an embodied virtual agent for cognitive behavior therapy that adapts its nonverbal behavior based on the detected emotion of the patient. Adaptive behavior contributes to a more human-like and engaged user experience, which makes patients feel more at ease, and hence increases the effectiveness of the treatment [Fitzpatrick et al., 2017; Woo et al., 2024]. The LALM is tested on two prompts, and fine-tuned using low-rank adaptation [Hu et al., 2021] on the RAVDESS dataset [Livingstone, 2018]. The two prompts differ in tone, as one is a straightforward instruction to output the primary emotion, while the other is formulated more suggestive and politely, and ends with a thank you. Although the LALM performed better on the straightforward prompt before fine-tuning, this difference diminished after fine-tuning, and the performance went up with 15.5 to 18.7 percent. Fine-tuning increased the model’s ability to distinguish between happy and calm instances, but decreased the performance on neutral and fearful instances. A bias towards certain emotions can negatively impact the treatment’s efficacy, as an inappropriate response of the agent may counter the goal of the treatment [Chakhtouna et al., 2026]. Therefore, it is paramount to keep professionals in the loop to monitor the patient’s well-being and interfere in cases where the virtual agent proves inadequate. An additional ethical concern is the privacy of patient’s confidential conversation with the agent. Their speech needs to be recorded, and40
awareness of this might cause them to behave differently, which in turn might impact the usefulness of the treatment. 

References: 

[Chakhtouna et al., 2026] Adil Chakhtouna, Sara Sekkate, and Abdellah Adib. Speech emotion recognition: A systematic mega-review of techniques and pipelines. Information Fusion, 131:104161, 2026. 

[Fitzpatrick et al., 2017] Kathleen Kara Fitzpatrick, Alison Darcy, and Molly Vierhile. Delivering cognitive behavior therapy to young adults with symptoms of depression and anxiety using a fully automated conversational agent (woe-bot): A randomized controlled trial. JMIR Ment Health, 4(2):e19, Jun 2017. 

[Goel et al., 2025] Arushi Goel, Sreyan Ghosh, Jaehyeon Kim, Sonal Kumar, Zhifeng Kong, Sang gil Lee, Chao-Han Huck Yang, Ramani Duraiswami, Dinesh Manocha, Rafael Valle, and Bryan Catanzaro. Audio flamingo 3: Advancing audio intelligence with fully open large audio language models, 2025. 

[Hu et al., 2021] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. Lora: Low-rank adaptation of large language models, 2021. 

[Livingstone, 2018] Russo Livingstone. The ryerson audio-visual database of emotional speech and song (ravdess): A dynamic, multimodal set of facial and vocal expressions in north american english. PLoS ONE, 13(5):0196391, 2018. 

[Woo et al., 2024] Jieyeon Woo, Kazuhiro Shidara, Catherine Achard, Hiroki Tanaka, Satoshi Nakamura, and Catherine Pelachaud. Adaptive virtual agent: Design and evaluation for real-time human-agent interaction. International Journal of Human-Computer Studies, 190:103321, 2024. 



