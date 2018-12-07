This webservice can be used to fetch the details of a Snake. This webservice anyhow needs to be preceded with the [API to get the list of snake nodes](https://github.com/gumdal/IndianSnakes-iOS/wiki/Webservice---Listing-of-snakes). We have to fetch the node ID (the primary key - **listing_nid**) from that API and use this webservice to get the details from this API for a particular node.

The consumer key and the consumer secret for 2 legged OAuth authentication (or Consumer key Authentication) can be found [here as mentioned in the previous post](https://github.com/gumdal/IndianSnakes-iOS/wiki/Authentication-for-Webservices).

Below are the details of the Snake detail webservice:

**Production Webservice URL**: 
* http://www.indiansnakes.org/snakes_of_india_detail/snake/
* http://www.indiansnakes.org/snakes_of_india_detail/snake/46.xml
* http://www.indiansnakes.org/snakes_of_india_detail/snake/46.json

**Development Webservice URL**: 
* http://www.development.indiansnakes.org/snakes_of_india_detail/snake/
* http://www.development.indiansnakes.org/snakes_of_india_detail/snake/46.xml
* http://www.development.indiansnakes.org/snakes_of_india_detail/snake/46.json

**It is important that the listing API and the detail API should update the same node in the client app**

**Detailed Description**: 
The response of the above Webservice is something like this:

```
{
  "body": {
    "und": [
      {
        "format": "filtered_html",
        "safe_summary": "",
        "safe_value": "Dorsal body- Body stout with keeled scales on the top and smooth on side dorsals. Scales have 2-4 different colors in a single specimen, generally glossy green dominant with blackish, brownish, reddish and yellowish color spots. Specimen from Maharastra have greyish-black color dominant on light colours. Juveniles have clear olive green color with black patches and yellow colour row in top scales.\nVentral body- Belly yellowish white(most commonly) or white mixed with red or green(rarely). Subcaudal scales paired in a zigzag manner, their color is similar to ventral scales but sometimes can be darker than ventrals.\nHead- Head triangular with smooth and shiny scales; broader than neck. Color shiny olive green or brownish mostly. Two black streaks starts from eyes and ends on posterior lip, the color of area between these stripes is lighter than rest of head part. Two yellow-black patches present on inner side of parietal scales very close to each other; may be absent in adults. Eyes have rounded pupil; tongue color purplish-black.\nTail- The tail also has highly keeled scales. Normal as typical range with pointed tip. Tail colorr almost same like rest of the dorsal body but usually without other color patches.\n",
        "summary": "",
        "value": "Dorsal body- Body stout with keeled scales on the top and smooth on side dorsals. Scales have 2-4 different colors in a single specimen, generally glossy green dominant with blackish, brownish, reddish and yellowish color spots. Specimen from Maharastra have greyish-black color dominant on light colours. Juveniles have clear olive green color with black patches and yellow colour row in top scales.\r\n\r\nVentral body- Belly yellowish white(most commonly) or white mixed with red or green(rarely). Subcaudal scales paired in a zigzag manner, their color is similar to ventral scales but sometimes can be darker than ventrals.\r\n\r\nHead- Head triangular with smooth and shiny scales; broader than neck. Color shiny olive green or brownish mostly. Two black streaks starts from eyes and ends on posterior lip, the color of area between these stripes is lighter than rest of head part. Two yellow-black patches present on inner side of parietal scales very close to each other; may be absent in adults. Eyes have rounded pupil; tongue color purplish-black.\r\n\r\nTail- The tail also has highly keeled scales. Normal as typical range with pointed tip. Tail colorr almost same like rest of the dorsal body but usually without other color patches."
      }
    ]
  },
  "changed": "1382293998",
  "cid": "0",
  "comment": "1",
  "comment_count": "0",
  "created": "1377935938",
  "data": "a:1:{s:17:\"mimemail_textonly\";i:0;}",
  "field_authors_contributors": {
    "und": [
      {
        "target_id": "107"
      },
      {
        "target_id": "91"
      }
    ]
  },
  "field_bite_symptoms": [],
  "field_categories": {
    "und": [
      {
        "value": "Snakes of India"
      },
      {
        "value": "Snakes of world"
      }
    ]
  },
  "field_category": {
    "und": [
      {
        "value": "Keelbacks"
      }
    ]
  },
  "field_characteristics_for_identi": {
    "und": [
      {
        "format": null,
        "safe_value": "Due to number of colour and patterns in dorsal body its not recommended to identify them by colour. ",
        "value": "Due to number of colour and patterns in dorsal body its not recommended to identify them by colour. "
      }
    ]
  },
  "field_common_names": {
    "und": [
      {
        "first": "English",
        "second": "Asiatic Water Snake"
      },
      {
        "first": "Kannada",
        "second": "ನೀರು ಹಾವು"
      },
      {
        "first": "Hindi",
        "second": "Paani wala saap"
      },
      {
        "first": "Marathi",
        "second": "Divad"
      },
      {
        "first": "Malayalam",
        "second": "പുളവന്‍, നീര്‍ക്കോലി"
      }
    ]
  },
  "field_diet": {
    "und": [
      {
        "format": null,
        "safe_value": " Feeds on variety of animals including fishes, toads & frogs(mostly), small mammals, lizards, other snakes; juveniles feeds on insects and tadpoles also.",
        "value": " Feeds on variety of animals including fishes, toads & frogs(mostly), small mammals, lizards, other snakes; juveniles feeds on insects and tadpoles also."
      }
    ]
  },
  "field_family": {
    "und": [
      {
        "value": "Natricidae"
      }
    ]
  },
  "field_habitat": {
    "und": [
      {
        "format": null,
        "safe_value": "Lives around any type of water body including lakes, river, pond, sewer line, logged water in agricultural lands, wells; can survive in moist surrounding without any water supply. Activity both diurnal and nocturnal. Behavior very alert, active and aggressive. On threatening rise its forebody and stretch it in fake hood manner. Gives painful bite by deep wounds. \r\nReproduction - Mating is from winter starting to middle of summer. Female lay up to 90 eggs in dry and moist place. Maximum hatchlings observe during late June to July.",
        "value": "Lives around any type of water body including lakes, river, pond, sewer line, logged water in agricultural lands, wells; can survive in moist surrounding without any water supply. Activity both diurnal and nocturnal. Behavior very alert, active and aggressive. On threatening rise its forebody and stretch it in fake hood manner. Gives painful bite by deep wounds. \r\nReproduction - Mating is from winter starting to middle of summer. Female lay up to 90 eggs in dry and moist place. Maximum hatchlings observe during late June to July."
      }
    ]
  },
  "field_iucn_status": [],
  "field_look_alikes": {
    "und": [
      {
        "target_id": "66"
      },
      {
        "target_id": "61"
      },
      {
        "target_id": "45"
      }
    ]
  },
  "field_references": {
    "und": [
      {
        "format": "filtered_html",
        "safe_value": "Agarwal I., Mistry V. K., Athreya R. (2010) A preliminary checklist of the reptiles of Eaglenest Wildlife Sanctuary, West Kameng district, Arunachal Pradesh, India. Russian Journal of Herpetology, Vol. 17, No. 2, 2010, pp. 81 – 93\nBoulenger G. A. (1893) Catalogue of the Snakes in the British Museum (Natural History). Vol. 1, London: Taylor and Francis.\nChandra K., Gajbe P. U. (2005) An inventory of herpetofauna of Madhya Pradesh and Chhattisgarh. Zoos' Print Journal 20(3): 1812-1819\nChandramouli S. R., Ganesh S. R. (2010) Herpetofauna of Southern Western Ghats, India − reinvestigated after decades. Taprobanica Vol. 02: NO. 02: pp. 72-85\nDas A., Bhattacharjee P. C. (2005) Reptilian fauna in and around Gauhati University Campus, Assam, India. Reptile Rap, No. 7, pp. 3-6\nDas A., Saikia U., Murthy B. H. C. K., Dey S., Dutta S. K. (2009) A herpetofaunal inventory of Barail Wildlife Sanctuary and adjacent regions, Assam, north-eastern India. Hamadryad Vol. 34, No. 1, pp. 117 – 134\nDutta S. K., Acharjyo L. N. (1995) Herpetofaunal resources and their conservation in Orissa, India. Zoos’ Print, Vol. 10, No. 7, pp. 5-8 \nGanesh S. R., Asokan J. R. (2010) Catalogue of Indian herpetological specimens in the collection of the Government Museum Chennai, India. Hamadryad Vol. 35, No. 1, pp. 46 – 63\nGanesh S. R., Chadramouli S. R., Sreekar R., Shankar P. G. (2013) Reptiles of the Central Western Ghats, India- A reappraisal and revised checklist, with emphasis on the Agumbe Plateau. Russian Journal of Herpetology. Vol. 20, No. 2, pp. 134- 142\nJoseph P., Mathew J. P., Thomas V. C. (2007) Scale morphology, arrangement and micro-ornamentation in Xenochrophis piscator (Schneider), Naja naja (Linn), and Eryx johni (Russell). Zoos’ Print Journal, 22(12): 2909-2912\nKannan P., Venkatraman C. (1998) Reptile fauna of Siruvani Hills, Nilgiri Biosphere Reserve, Tamil Nadu. Cobra, Vo. 33, pp. 6-9\nMurthy T. S. N. (2006) Fauna of Biligiri Rangaswamy Temple Wildlife Sanctuary, Conservation Area Series. Zool. Surv. India, 27: 233-238 \nNath A., Singha H., Das, A. (2011) Snakes of Bongaigaon Municipality Area, Assam, India. Reptile Rap, No. 13, pp. 9-13\nPurkayastha J., Das S., Sengupta S. (2011) Urban herpetofauna: a case study in Guwahati City of Assam, India. Herpetology Notes, volume 4: 195-202\nSrinivasulu C., Das I. (2008) The Herpetofauna of Nallamala Hills, Eastern Ghats, India: an annotated checklist, with remarks on nomenclature, taxonomy, habitat use, adaptive types and biogeography. Asiatic Herpetological Research, Vol. 11, pp.110–131\nThakur S. (2011) A note on snakes of Kanha National Park and surrounding areas. Reptile Rap, No. 11, pp. 2-5\nThite V. K., Nerlekar A. N. (2012) Checkered keelback water snake Xenochropis piscator (Schneider, 1799) in the diet of Garden Calotes Calotes versicolor (Daudin, 1802). Herpetology Notes, volume 5: 518\nVogel G., David P. (2006) On the taxonomy of the Xenochrophis piscator complex (Serpentes, Natricidae). Herpetologia Bonnensis II, pp. 241-246\nVogel G., David, P., (2012) A revision of the species group of Xenochrophis piscator (Schneider, 1799) (Squamata: Natricidae). Zootaxa 3473: 1–60\nVogel G., Han-Yuen H. K. (2010) Death feigning behavior in three Colubrid species of tropical Asia. Russian Journal of Herpetology, Vol. 17, No. 1, 2010, pp. 15 – 21\nBOOKS \nAlbert C. L. G. Günther (1864) The Reptiles of British India. London: Published for the Ray Society by Robert Hardwicke\nGeorge A. Boulenger (1890) The fauna of British India including Ceylon and Burma, Reptilia and Batrachia. London: Taylor and Francis.\nJayaditya Purkayastha (2013) An Amateur’s Guide to Reptiles of Assam. EBH Publishers(India)\nMalcolm A. Smith (1943) The fauna of British India, Ceylon and Burma including the whole of The Indo-Chinese Sub-region, Reptilia and Amphibia. Vol 3 Serpentes. Taylor & Francis, London. \nRafaqat Masroor (2012) A Contribution to the Herpetology of Northern Pakistan. Ithaca SSAR\nRomulus Whitaker (2005) Common Indian Snakes, A Field Guide. Macmillian Publishers\nRomulus Whitaker & Ashok Captain (2004) Snakes of India, The Field Guide. Draco Books\nT. S. N. Murthy (1990) Illustrated Guide to the Snakes of the Western Ghats, India. Records of the Zoological Survey of India, Occasional Paper No. 114\nT. S. N. Murthy (2010) The Reptile Fauna of India. B. R. Publishing Corporation\n",
        "value": "Agarwal I., Mistry V. K., Athreya R. (2010) A preliminary checklist of the reptiles of Eaglenest Wildlife Sanctuary, West Kameng district, Arunachal Pradesh, India. Russian Journal of Herpetology, Vol. 17, No. 2, 2010, pp. 81 – 93\r\n\r\nBoulenger G. A. (1893) Catalogue of the Snakes in the British Museum (Natural History). Vol. 1, London: Taylor and Francis.\r\n\r\nChandra K., Gajbe P. U. (2005) An inventory of herpetofauna of Madhya Pradesh and Chhattisgarh. Zoos' Print Journal 20(3): 1812-1819\r\n\r\nChandramouli S. R., Ganesh S. R. (2010) Herpetofauna of Southern Western Ghats, India − reinvestigated after decades. Taprobanica Vol. 02: NO. 02: pp. 72-85\r\n\r\nDas A., Bhattacharjee P. C. (2005) Reptilian fauna in and around Gauhati University Campus, Assam, India. Reptile Rap, No. 7, pp. 3-6\r\n\r\nDas A., Saikia U., Murthy B. H. C. K., Dey S., Dutta S. K. (2009) A herpetofaunal inventory of Barail Wildlife Sanctuary and adjacent regions, Assam, north-eastern India. Hamadryad Vol. 34, No. 1, pp. 117 – 134\r\n\r\nDutta S. K., Acharjyo L. N. (1995) Herpetofaunal resources and their conservation in Orissa, India. Zoos’ Print, Vol. 10, No. 7, pp. 5-8 \r\n\r\nGanesh S. R., Asokan J. R. (2010) Catalogue of Indian herpetological specimens in the collection of the Government Museum Chennai, India. Hamadryad Vol. 35, No. 1, pp. 46 – 63\r\n\r\nGanesh S. R., Chadramouli S. R., Sreekar R., Shankar P. G. (2013) Reptiles of the Central Western Ghats, India- A reappraisal and revised checklist, with emphasis on the Agumbe Plateau. Russian Journal of Herpetology. Vol. 20, No. 2, pp. 134- 142\r\n\r\nJoseph P., Mathew J. P., Thomas V. C. (2007) Scale morphology, arrangement and micro-ornamentation in Xenochrophis piscator (Schneider), Naja naja (Linn), and Eryx johni (Russell). Zoos’ Print Journal, 22(12): 2909-2912\r\n\r\nKannan P., Venkatraman C. (1998) Reptile fauna of Siruvani Hills, Nilgiri Biosphere Reserve, Tamil Nadu. Cobra, Vo. 33, pp. 6-9\r\n\r\nMurthy T. S. N. (2006) Fauna of Biligiri Rangaswamy Temple Wildlife Sanctuary, Conservation Area Series. Zool. Surv. India, 27: 233-238 \r\n\r\nNath A., Singha H., Das, A. (2011) Snakes of Bongaigaon Municipality Area, Assam, India. Reptile Rap, No. 13, pp. 9-13\r\n\r\nPurkayastha J., Das S., Sengupta S. (2011) Urban herpetofauna: a case study in Guwahati City of Assam, India. Herpetology Notes, volume 4: 195-202\r\n\r\nSrinivasulu C., Das I. (2008) The Herpetofauna of Nallamala Hills, Eastern Ghats, India: an annotated checklist, with remarks on nomenclature, taxonomy, habitat use, adaptive types and biogeography. Asiatic Herpetological Research, Vol. 11, pp.110–131\r\n\r\nThakur S. (2011) A note on snakes of Kanha National Park and surrounding areas. Reptile Rap, No. 11, pp. 2-5\r\n\r\nThite V. K., Nerlekar A. N. (2012) Checkered keelback water snake Xenochropis piscator (Schneider, 1799) in the diet of Garden Calotes Calotes versicolor (Daudin, 1802). Herpetology Notes, volume 5: 518\r\n\r\nVogel G., David P. (2006) On the taxonomy of the Xenochrophis piscator complex (Serpentes, Natricidae). Herpetologia Bonnensis II, pp. 241-246\r\n\r\nVogel G., David, P., (2012) A revision of the species group of Xenochrophis piscator (Schneider, 1799) (Squamata: Natricidae). Zootaxa 3473: 1–60\r\n\r\nVogel G., Han-Yuen H. K. (2010) Death feigning behavior in three Colubrid species of tropical Asia. Russian Journal of Herpetology, Vol. 17, No. 1, 2010, pp. 15 – 21\r\n\r\n\r\nBOOKS \r\n\r\nAlbert C. L. G. Günther (1864) The Reptiles of British India. London: Published for the Ray Society by Robert Hardwicke\r\n\r\nGeorge A. Boulenger (1890) The fauna of British India including Ceylon and Burma, Reptilia and Batrachia. London: Taylor and Francis.\r\n\r\nJayaditya Purkayastha (2013) An Amateur’s Guide to Reptiles of Assam. EBH Publishers(India)\r\n\r\nMalcolm A. Smith (1943) The fauna of British India, Ceylon and Burma including the whole of The Indo-Chinese Sub-region, Reptilia and Amphibia. Vol 3 Serpentes. Taylor & Francis, London. \r\n\r\nRafaqat Masroor (2012) A Contribution to the Herpetology of Northern Pakistan. Ithaca SSAR\r\n\r\nRomulus Whitaker (2005) Common Indian Snakes, A Field Guide. Macmillian Publishers\r\n\r\nRomulus Whitaker & Ashok Captain (2004) Snakes of India, The Field Guide. Draco Books\r\n\r\nT. S. N. Murthy (1990) Illustrated Guide to the Snakes of the Western Ghats, India. Records of the Zoological Survey of India, Occasional Paper No. 114\r\n\r\nT. S. N. Murthy (2010) The Reptile Fauna of India. B. R. Publishing Corporation\r\n"
      }
    ]
  },
  "field_scalation_dorsal": {
    "und": [
      {
        "format": null,
        "safe_value": "Keeled scales with 19:19:17 rows.",
        "value": "Keeled scales with 19:19:17 rows."
      }
    ]
  },
  "field_scalation_head": {
    "und": [
      {
        "format": null,
        "safe_value": "9 Supralabials; 4th & 5th touches eyes while 6th SL is excluded clearly by 3rd postocular; 1 Preocular; 1 well defined Loreal; 3 Postocular; Temporals 2+2 or 2+3. ",
        "value": "9 Supralabials; 4th & 5th touches eyes while 6th SL is excluded clearly by 3rd postocular; 1 Preocular; 1 well defined Loreal; 3 Postocular; Temporals 2+2 or 2+3. "
      }
    ]
  },
  "field_scalation_sub_caudal": {
    "und": [
      {
        "format": null,
        "safe_value": "70-97; paired.",
        "value": "70-97; paired."
      }
    ]
  },
  "field_scalation_ventral": {
    "und": [
      {
        "format": null,
        "safe_value": "122-158; Anal divided or undivided.",
        "value": "122-158; Anal divided or undivided."
      }
    ]
  },
  "field_scientific_name": {
    "und": [
      {
        "field_coll_sci_describer": {
          "und": [
            {
              "format": null,
              "safe_value": "Schneider, 1799",
              "value": "Schneider, 1799"
            }
          ]
        },
        "field_coll_sci_name": {
          "und": [
            {
              "format": null,
              "safe_value": "Xenochrophis piscator",
              "value": "Xenochrophis piscator"
            }
          ]
        }
      }
    ]
  },
  "field_snake_distribution": {
    "und": [
      {
        "description": "",
        "display": "1",
        "fid": "130",
        "filemime": "application/vnd.google-earth.kml+xml",
        "filename": "CheckeredKeelback.kml",
        "filesize": "7628",
        "rdf_mapping": [],
        "status": "1",
        "timestamp": "1377941873",
        "type": "undefined",
        "uid": "91",
        "uri": "public://snakes/KML/CheckeredKeelback.kml"
      }
    ]
  },
  "field_snake_photographs": {
    "und": [
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "392",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback E (5 of 7).jpg",
              "filesize": "291376",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1380806799",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback E (5 of 7)_3.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": [],
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "394",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback E (4 of 7).jpg",
              "filesize": "539566",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1380806799",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback E (4 of 7)_0.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Jabalpur, Madhya Pradesh",
              "value": "Jabalpur, Madhya Pradesh"
            }
          ]
        },
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "395",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback E (6 of 7).jpg",
              "filesize": "684423",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1380806799",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback E (6 of 7)_1.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Dark colour form. Jabalpur, Madhya Pradesh",
              "value": "Dark colour form. Jabalpur, Madhya Pradesh"
            }
          ]
        },
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "396",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback E (1 of 7).jpg",
              "filesize": "686617",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1380806799",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback E (1 of 7)_1.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Reddish-brown variety. Jabalpur, Madhya Pradesh : checkered keelback, Xenochrophis Piscator : non venomous",
              "value": "Reddish-brown variety. Jabalpur, Madhya Pradesh : checkered keelback, Xenochrophis Piscator : non venomous"
            }
          ]
        },
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "397",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback E (7 of 7).jpg",
              "filesize": "284616",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1380806799",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback E (7 of 7)_0.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Another form of red colour. Jabalpur, Madhya Pradesh. ",
              "value": "Another form of red colour. Jabalpur, Madhya Pradesh. "
            }
          ]
        },
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "398",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback E (2 of 7).jpg",
              "filesize": "626376",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1380806799",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback E (2 of 7)_0.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Lateral view of forebody. head of Xenochrophis piscator",
              "value": "Lateral view of forebody. head of Xenochrophis piscator"
            }
          ]
        },
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "802",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback.jpg",
              "filesize": "293419",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1381757422",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Ventral view of live Xenochrophis piscator",
              "value": "Ventral view of live Xenochrophis piscator"
            }
          ]
        },
        "field_field_coll_pic_fotographer": []
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "907",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback - Copy.jpg",
              "filesize": "369092",
              "height": "570",
              "image_dimensions": {
                "height": "570",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1382293836",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback - Copy_0.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Xenochrophis piscator (Checkered Keelback) feeding on its natural habitat. ",
              "value": "Xenochrophis piscator (Checkered Keelback) feeding on its natural habitat. "
            }
          ]
        },
        "field_field_coll_pic_fotographer": {
          "und": [
            {
              "format": null,
              "safe_value": "Vinayak Bhat",
              "value": "Vinayak Bhat"
            }
          ]
        }
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "875",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback - Copy.jpg",
              "filesize": "220730",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1382022464",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback - Copy.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": [],
        "field_field_coll_pic_fotographer": {
          "und": [
            {
              "format": null,
              "safe_value": "Abhilash Arjunan",
              "value": "Abhilash Arjunan"
            }
          ]
        }
      },
      {
        "field_coll_pic": {
          "und": [
            {
              "alt": "",
              "fid": "882",
              "field_caption": [],
              "field_file_image_alt_text": [],
              "field_file_image_title_text": [],
              "field_photographer": [],
              "filemime": "image/jpeg",
              "filename": "Checkered Keelback albino - Copy.jpg",
              "filesize": "302344",
              "height": "571",
              "image_dimensions": {
                "height": "571",
                "width": "800"
              },
              "rdf_mapping": [],
              "status": "1",
              "timestamp": "1382071830",
              "title": "",
              "type": "image",
              "uid": "91",
              "uri": "public://snakes/image/Checkered Keelback albino - Copy.jpg",
              "width": "800"
            }
          ]
        },
        "field_field_coll_pic_caption": {
          "und": [
            {
              "format": null,
              "safe_value": "Albino Xenochrophis piscator (Checkered Keelback)",
              "value": "Albino Xenochrophis piscator (Checkered Keelback)"
            }
          ]
        },
        "field_field_coll_pic_fotographer": {
          "und": [
            {
              "format": null,
              "safe_value": "Sanath Krishna",
              "value": "Sanath Krishna"
            }
          ]
        }
      }
    ]
  },
  "field_synonyms_name": {
    "und": [
      [],
      [],
      [],
      [],
      [],
      [],
      [],
      []
    ]
  },
  "field_tags": [],
  "field_toxicity": {
    "und": [
      {
        "value": "Non Venomous"
      }
    ]
  },
  "field_venom_type": [],
  "language": "und",
  "last_comment_name": null,
  "last_comment_timestamp": "1377935938",
  "last_comment_uid": "91",
  "log": "",
  "name": "Vivek Sharma",
  "nid": "46",
  "path": "http://www.indiansnakes.org/content/checkered-keelback",
  "picture": "0",
  "promote": "1",
  "rdf_mapping": {
    "body": {
      "predicates": [
        "content:encoded"
      ]
    },
    "changed": {
      "callback": "date_iso8601",
      "datatype": "xsd:dateTime",
      "predicates": [
        "dc:modified"
      ]
    },
    "comment_count": {
      "datatype": "xsd:integer",
      "predicates": [
        "sioc:num_replies"
      ]
    },
    "created": {
      "callback": "date_iso8601",
      "datatype": "xsd:dateTime",
      "predicates": [
        "dc:date",
        "dc:created"
      ]
    },
    "last_activity": {
      "callback": "date_iso8601",
      "datatype": "xsd:dateTime",
      "predicates": [
        "sioc:last_activity_date"
      ]
    },
    "name": {
      "predicates": [
        "foaf:name"
      ]
    },
    "rdftype": [
      "sioc:Item",
      "foaf:Document"
    ],
    "title": {
      "predicates": [
        "dc:title"
      ]
    },
    "uid": {
      "predicates": [
        "sioc:has_creator"
      ],
      "type": "rel"
    }
  },
  "revision_timestamp": "1382293998",
  "revision_uid": "91",
  "status": "1",
  "sticky": "0",
  "title": "Checkered Keelback",
  "tnid": "0",
  "translate": "0",
  "type": "snake_article",
  "uid": "91",
  "vid": "776"
}
```