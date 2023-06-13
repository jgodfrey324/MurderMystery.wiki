### session: {
        user: {
            first_name,
            last_name,
            username
        }
    }
### notes: {
        note_id: {
            text
        }
    }
### items: {
        item_id: {
            name,
            is_food,
            description,
            image
        }
    }
### backpack: 
        [item_id, item_id, ...]
### characters: {
        character_id: {
                first_name,
                last_name,
                character_description: {
                    gender,
                    height,
                    age,
                    hair_color,
                    occupation: {
                        employer,
                        job_title
                    }
                }
        }
    }
### suspect_list: 
        [character_id, character_id, ...]
### people_met: 
        [character_id, character_id, ...]
       
                    