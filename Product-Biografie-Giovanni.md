### Product Biografie

> In de Product Biografie hou je per week bij wat je allemaal hebt gedaan. Je schrijft over het proces, de iteraties, de werkwijze en de planning. Ook schetsen, testen, voorbeeld code en inspiratie zijn deel van de Product Biografie. De Product Biografie is individueel, ook als je in een team werkt.

- Process
- Iteraties
- Werkwijze
- Planning
- Schetsen
- Testen
- Voorbeeld Code
- Inspiratie

## Planning

| Planning 2023                                 | Maandag            | Dinsdag           | Woensdag                    | Donderdag       | Vrijdag    |
| --------------------------------------------- | ------------------ | ----------------- | --------------------------- | --------------- | ---------- |
| [Week 1](#week-1)     <br/>`26 Mei → 2 Juni`  | Tweede pinksterdag | 9:30 Kickoff @CMD | [Debriefing](Debriefing.md) |                 | Iteratie 1 |
| [Week 2](#week-2)  <br/>`5 Juni → 9 Juni`     | Standup & Checkup  |                   | Reviews                     | CSS Day         | Iteratie 2 |
| [Week 3](#week-3)    <br/>`12 Juni → 16 Juni` | Standup & Checkup  |                   | Reviews                     | Reviews         | Iteratie 3 |
| [Week 4](#week-4)<br/>`19 Juni → 23 Juni`     | Standup & Checkup  |                   | Reviews                     | Reviews         | Iteratie 4 |
| [Week 5](#week-5)    <br/>`26 Juni → 30 Juni` | EXPO voorbereiden  |                   |                             | Final prototype | EXPO       |

## Werkwijze

Om ervoor te zorgen dat het project zo gemakkelijk mogelijk verloopt, gebruiken we deze tools omdat ze specifiek zijn ontworpen om teamwork makkelijker te maken en de samenwerking te verbeteren.

### Setup

- [`Notion`](https://giovannid.notion.site/MeesterProef-5e247ecaa73848ee8950ad67b2b3f977?pvs=4)
   - Project Management
      - View Project Issues
   - Calendar
   - Task List
   - Resource Sharing
- [`Figma`](https://www.figma.com/files/team/1109501840982451480)
   - Design Docs
- [`Github`](https://github.com/giovannidw/HitLoop/)
   - Version Control
   - Deployment
   - issues

### Code Style Guidelines

#### Prettier

```js
{
  "$schema": "https://json.schemastore.org/prettierrc",
  "semi": false,
  "tabWidth": 2,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "none"
}
```

#### ESLint

```js
/* eslint-env node */
require('@rushstack/eslint-patch/modern-module-resolution')

module.exports = {
  root: true,
  extends: [
    'plugin:vue/vue3-essential',
    'eslint:recommended',
    '@vue/eslint-config-prettier/skip-formatting'
  ],
  parserOptions: {
    ecmaVersion: 'latest'
  },
  rules: {
    "no-unused-vars": "off"
  }
}
```

## Week 1

`26 Mei → 2 Juni 2023`

### Research

**MindMap**

![mindmap](./assets/MindMap.png)

Hardcoded Sequencer







### Planning

**Voor volgende week:**

- Nieuwe rij kunnen toevoegen en verwijderen
- ook de sample wijzigen
- experimenteren met de layout/visuals
- Met Robbert bespreken over VueJS

### 1e Iteratie

## Week 2

`June 5, 2023 → June 9, 2023` 

### Data Cleaning

Base URL: `https://api-hitloop.responsible-it.nl/`

Sample List URL: `https://api-hitloop.responsible-it.nl/samples_test_list?sample_pack=b`

Sample File URL: `https://api-hitloop.responsible-it.nl/test_samples?sample_pack=b&file=fileName.wav`

Sample List URL response

```js
{
  "files": [
    "crash_1_0_IJ-pont_varen.wav",
    "crash_1_0_Tram_noodrem_Amsterdam.wav",
    "crash_1_0_Tramhalte_Amsterdam.wav",
    "crash_1_2_Tramhalte_Amsterdam.wav",
    "crash_1_3_Tramhalte_Amsterdam.wav",
    "crash_1_4_Tramhalte_Amsterdam.wav",
    "crash_1_5_Tramhalte_Amsterdam.wav",
    "kick_2_0_REPORTAGE OVER DE METRO.wav",
    "kick_2_0_TRAM AMSTERDAM-ZANDVOORT.wav",
    "kick_2_0_Tram_oudeelektrischetramstop.wav",
    "kick_2_1_REPORTAGE OVER DE METRO.wav",
    "sfx_2_0_TRAM AMSTERDAM-ZANDVOORT.wav",
    "sfx_2_0_Tramhalte_Amsterdam.wav",
    "sfx_2_1_Tramhalte_Amsterdam.wav",
    "sfx_2_2_Tramhalte_Amsterdam.wav",
    "sfx_2_3_Tramhalte_Amsterdam.wav",
    "sfx_2_4_Tramhalte_Amsterdam.wav",
    "snare_1_0_REPORTAGE OVER DE METRO.wav",
    "snare_1_0_TRAM AMSTERDAM-ZANDVOORT.wav",
    "snare_1_0_Tram_oudeelektrischetramstopt.wav",
    "snare_1_0_Tramhalte_Amsterdam.wav",
    "snare_1_1_REPORTAGE OVER DE METRO.wav",
    "snare_2_0_REPORTAGE OVER DE METRO.wav",
    "snare_2_0_TRAM AMSTERDAM-ZANDVOORT.wav",
    "snare_2_1_REPORTAGE OVER DE METRO.wav"
  ]
}
```

`https://api-hitloop.responsible-it.nl/test_samples?sample_pack=b&file=crash_1_0_IJ-pont_varen.wav`

https://api-hitloop.responsible-it.nl/samples_test_list?sample_pack=b

```js
const sampleData = await getSampleData(apiBaseURL, samplePack.value)
```

```js
export const getSampleData = async (BASE_URL, samplePack, file) => {
  let samplePackQuery = `?sample_pack=${samplePack}`
  let samplePackQueryFile = `?sample_pack=${samplePack}&file=`
  let URL = ref(null)
  const sampleFileURL = url + sampleFilePath + samplePackQueryFile

  // https://api-hitloop.responsible-it.nl/test_samples?sample_pack=b&file=crash_1_0_IJ-pont_varen.wav
  const result = ref(null)
  if (url !== BASE_URL) {
    console.log(`${url} is not ${BASE_URL}`)
  }
    URL.value = BASE_URL + sampleListPath + samplePackQuery
  try {
    const { data, isFetching, error } = await useFetch(URL, { refetch: true }).json()
    if (data || !isFetching) {
      result.value = await createSampleObjectList(data, sampleFileURL)
      if (result.value !== null) {
        return result
      }
    }
  } catch (error) {
    console.log('Error')
    console.log(error)
  }
}
```

```js
export const createSampleObjectList = async (sampleData, url) => {
  const data = sampleData.value
  let id = 0
  let currentNote = 21 // MIDI note value for A0 (lowest note)
  const sampleObjectList = data.files
    .map((str) => {
      const regex = /^(hi-hat|.+)[-_\s](\d+)_(\d+)_(.+)\.wav$/
      const matches = str.match(regex)
      if (matches && matches.length === 5) {
        const [, type, version1, version2, name] = matches
        const version = `${version1}.${version2}`
        const nameOnly = name.replace(/_/g, '-')
        let sampleType = type
        if (type === 'hi-hat') {
          sampleType = 'Hi-Hat'
        }
        try {
          const note = getValidMidiNoteFromId(currentNote) // Get a valid MIDI note value based on currentNote
          if (note === null) {
            // If there are no available MIDI notes, skip this sample
            return null
          }
          const encodedStr = encodeURIComponent(str)
          // const nameCaseChange = useChangeCase(nameOnly, 'capitalCase')
          const sampleObject = {
            id: id,
            name: name.replace(/_/g, '-'),
            type: sampleType.charAt(0).toUpperCase() + sampleType.slice(1),
            version,
            file: str,
            url: url + encodedStr,
            sampleId: note.midiNote,
            note: note.normalNote
          }
          id++
          currentNote = currentNote % 12 === 7 ? currentNote + 1 : currentNote + 2
          if (currentNote > 127) {
            // Reset currentNote if it exceeds the maximum MIDI note value
            currentNote = 21
          }
          return sampleObject
        } catch (error) {
          console.error(error)
          // Handle any specific error if needed
          return null
        }
      } else {
        // Handle invalid file name format if needed
        return null
      }
    })
    .filter((obj) => obj !== null)
  return sampleObjectList
}
```

### State Management

Because most logic was used in more than one component. and multiple components where dependent on the same state. we decided it was a good idea to implement state management.

In the vueJS docs pinia was recomended because of how it is integrated with the vuejs composition API.

The only thing i had to get used to is not directly modify a state in a component, but write a function in the pinia state that modifies this state.

To toggle a step in a sequence for example.

in VueJS without state management

## Week 3

`June 12, 2023 → June 16, 2023`

#### Deze Week

- experimenteren met de circles
- in elkaar, dunne lijn met rondje etc
- maak meerdere versies en kies de leukste uit voor volgende week.
- zelf midi maken laten genereren eventueel ook bewerken.
- data opslaan met structuur die ook geladen kan worden.
- geluid visualisatie experimenteren.

## Week 4

> June 19, 2023 → June 23, 2023 

## Week 5

> `June 26, 2023 → June 30, 2023`



[Reflectie](./Reflectie-Giovanni)
