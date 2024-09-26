1. NonverbalBehaviorGeneratorSystem.cs:GetNonvernalBehavior()
* Purpose:
  * Generates XML text that defines the type and timing of nonverbal behaviors (NVBG).
* Prerequisite: 
  * NonverbalBehaviorGeneratorSystem.cs::StartProcess() must be called beforehand to register a character in the internal dictionary.
* Internal pipeline:
  * Request NVBG result through NVBG.cs::ProcessAsync().
  * Callback on completion with generated XML text.
* Note: Special characters such as , &, ^, % may cause errors during processing.
2. TtsReader.cs::ReadTtsXml()
* Purpose:
  * Parses and marks the timing of the lip sync visemes.
* Prerequisite
  * Prepare an audio file of the character’s utterance, compatible with UnityEngine.AudioClip.
* Use the XML generated from the previous step as a parameter.
3. VisemeFormatConverter::ConvertTtsToFaceFx()
* Use TtsReader.TtsData generated from Step 2 as a parameter.
* Purpose:
  * Generate FaceFx curve information
4. AudioSpeechFile.cs::CreateAudioSpeechFile()
* Purpose:
  * Generates an AudioSpeechFile that stores all the necessary parameters for a character to speak and move.
* Use files generated from Steps 1 and 3, along with the audio file, as parameters.
5. MecanimManager.cs::FindAudioFiles()
* Purpose:
  * Finds and caches AudioSpeechFile in the scene.
6. MecanimCharacter.cs::PlayAudio()
* Purpose:
  * Plays an audio clip with matching facial animation using the AudioSpeechFile generated from Step 4.
* Prerequisite:
  * The character must be registered in MecanimManager.cs::m_characterList.
  * Check MecanimCharacter requirements.
7. MecanimCharacter.cs::PlayXml()
* Purpose:
  * Plays NVBG animations using the AudioSpeechFile generated from Step 4.
  * Internal pipeline:
    * BMLEventHandler.cs::SetBMLTiming()
    * BMLEventHandler.cs::LoadXMLBMLStrings()
      * Parses XML and BML files to match the timing of nonverbal behavior with lip sync.
* Prerequisite:
  * The character must be registered in MecanimManager.cs::m_characterList.
  * A cutscene object must be present in the scene (included in the RideSystemsVH prefab).
  * Check MecanimCharacter requirements.
