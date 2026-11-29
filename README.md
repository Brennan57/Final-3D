# GDIM 31 Final: 3D
## Devlogs

## In Class

Made the enviornment for the game and researched mouse buttons and buttons so i can code for a later time.

### Milestone 1
[Diagram](https://docs.google.com/drawings/d/1lyUvX9xFl_Ke62FUQqgeqB9A1h8SJJEp1YE0m3SWVpc/edit)

One techincal problem that I encountered while creating the game was using a NavMeshAgent on the player. This caused the player to not be able to jump since the player needed to be in contacted with the terrain it was on. I did not know this while coding the player, so when I treid writing code to make it jump, it would just stand still. I would then put code that manually changed the player's y-position, _playerRigidbody.transform.position = new Vector3(50,10,25);. To my suprise, it stayed on the floor, so I put debug.log at the start and end of my code to print out the position of the player


if(Input.GetKeyDown(KeyCode.Space)&&_isGrounded){
    
            //Debug.Log(_playerRigidbody.transform.position);
            _animator.SetBool("jumping",true);
            _playerRigidbody.isKinematic = false;
            //_playerRigidbody.transform.position = new Vector3(50,10,25);
            

            _playerRigidbody.AddForce(Vector3.up * _jump, ForceMode.Impulse);
            _isGrounded=false;
            //Debug.Log(_playerRigidbody.transform.position);
        }. 

The results showed that it was changing positions, but it always ended up back at the floor. I went to the player game object and tried disableing the NavMeshAgent. The player finially was able to be in the air, so I commented the code that set the player's position manually. When I didn't have a NavMeshAgent, the player would just phase right through the floor. I realize that my player didn't have any type of collition componant. I gave it a box componant, and it was able to stand, jump, and move!

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
Playtest Report for Rodrigo Cruz

Good job on your milestone 1, but the game space is a bit tight and was personally hard to move around, especially when there was so much friction on the platforms; I was just hugging the side of them and floated in the air. Another thing is that when you press space in the air, it does the jumping animation.

#### Report 2
Playtest Report for David Lee

Good job on your milestone 1, but I noticed that the bolder that is supposed to act like your obstical gets pushed by the deer and katamari (which im pretty sure is not what it is supposed to do). You also can't go under a pavilion, and you can't pick up the lizards/NPCs (they also don't walk). Oh and there's a bug that just has the player spin rapidly during the game over, so my might want ot freeze rotation.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)