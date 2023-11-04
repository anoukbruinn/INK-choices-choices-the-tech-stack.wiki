## Project aanmaken in Dato 

Na het installeren van Nuxt.js moet je om te beginnen met bouwen eerst een project aanmaken in Dato. 
<img width="800" alt="Scherm­afbeelding 2023-11-04 om 11 46 52" src="https://github.com/anoukbruinn/INK-choices-choices-the-tech-stack/assets/112856687/7cb8d868-7598-4ab1-99b9-60ca4c338e9a">

### Model aanmaken 

Allereerst heb ik verschillende soorten models aangemaakt, zodat ik verschillende pagina's heb of bijvoorbeeld een header. 

<img width="800" alt="Scherm­afbeelding 2023-11-04 om 11 48 49" src="https://github.com/anoukbruinn/INK-choices-choices-the-tech-stack/assets/112856687/36e56780-ab9c-40e8-af75-66ae7be4c797">

### Content toevoegen

In het model heb ik content toegevoegd met fields. Er zijn verschillende dingen die je kunt toevoegen. Hier zijn alle fields te zien.

<img width="800" alt="Scherm­afbeelding 2023-11-04 om 11 53 06" src="https://github.com/anoukbruinn/INK-choices-choices-the-tech-stack/assets/112856687/e2bde882-19fd-4280-8269-2dbc4df7826b">

Zo ziet het eruit als je verschillende fields hebt toegevoegd. 

<img width="800" alt="Scherm­afbeelding 2023-11-04 om 11 52 09" src="https://github.com/anoukbruinn/INK-choices-choices-the-tech-stack/assets/112856687/b3155d54-71aa-47a1-a944-aa689e90a8af">

## CDA playground 

In de CDA playground kan je alle data toevoegen door het zo op deze manier met fetch toe te kunnen voegen aan je code. 


Daarvoor moest je deze code toevoegen:

```js

export default (options) => {
  const { query, variables = {} } = options;
  const runtimeConfig = useRuntimeConfig();
  const key = JSON.stringify(options);
  return useFetch('https://graphql.datocms.com', {
    key,
    method: 'POST',
    headers: {
      Authorization: `Bearer ${runtimeConfig.public.datoCmsToken}`,
    },
    body: {
      query,
      variables,
    },
    transform: ({ data, errors }) => { 
      if(errors) throw new errors;
      
      return data;
     },
  });
};

```
Om de Data toe te voegen moest je bijvoorbeeld deze code toevoegen.

```js

query MyQuery {
  home {
    title
    id
    paragraph1
    aboutUs
    legends
    numbers
   	story
   	become
    whatIsFootball
    becomeSponsor

  }

```

Deze code krijg je door dit toe te voegen in de CDA playground.

<img width="800" alt="Scherm­afbeelding 2023-11-04 om 11 55 00" src="https://github.com/anoukbruinn/INK-choices-choices-the-tech-stack/assets/112856687/21225ed2-efd1-41be-96ca-5114e3e1a75c">

### Content toevoegen aan de fields

De content kun je toevoegen in de content pagina, hier kun je ook verschillende talen toevoegen. Op mijn website moet het ook in het Portugees. Deze heb ik dus toegevoegd

<img width="800" alt="Scherm­afbeelding 2023-11-04 om 12 01 52" src="https://github.com/anoukbruinn/INK-choices-choices-the-tech-stack/assets/112856687/6a5d4b82-9685-48ce-acf8-45e3877105e2">



