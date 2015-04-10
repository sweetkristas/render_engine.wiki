# Introduction
In order to support nicer graphical effects a new particle system was developed. The code consists of Particle System's, Techniques, Emitters and Affectors. A Particle System is a an entity containing multiple Techniques, Techniques contain Emitters and Affectors. Emitters emit particles, other emitters, affectors and even new particle systems. Affectors alter parameters of the emitted elements, generally in a time varying manner.

## Quick Example

The following is a particle system definition.

    {
    id: 'stars',
    camera: { name: 'psc_cam', type: 'orthogonal', ortho_window: [0, 800, 0, 600] },
    scale_velocity: -20,
    technique: [{
        position: [400, 300],
        ignore_global_model: true,
        visual_particle_quota: 10,
        texture: { image: 'pu_flare_12_256x256.png', address_mode: 'clamp' },
        blend: 'add',
        depth_write: false,
        depth_check: false,
        default_particle_width: 50,
        default_particle_height: 50,
        emitter: [{
            type: 'point',
            emission_rate: 12,
            duration: 10,
            time_to_live: 4,
            velocity: 6,
            angle: 360,
        }],
        affector: [{
            type: 'color',
            time_colour: [{time: 0, color: [0.8, 0, 0.6, 1.0]}, {time: 0.8, color: [0.5, 0, 0.2, 0.7]}, {time: 1, color:[0,0,0,0]}],
        },{
            type: 'vortex',
            rotation_axis: [0, 0, 1], 
            rotation_speed: { type: 'dyn_random', min: 5, max: 10 },
        }],
    }],
    }

Let's take it apart, piece-by-piece.

    id: 'stars',

This just gives the particle system a reference identifier.

    camera: { name: 'psc_cam', type: 'orthogonal', ortho_window: [0, 800, 0, 600] },

This defines a camera (i.e. view and projection matrices) to use. This can be an orthogonal or perspective.

    scale_velocity: -20,

This lines says that every velocity in the particle system should be multiplied by -20.

    technique: [{

This starts the definition of a list of techniques, though in this case there is only one.

    position: [400, 300],

This is the position of the particle system, usually relative to the object to which it is attached. Because the camera is defined to be 800 x 600, this centers technique.

        ignore_global_model: true,

This flag forces the model matrix to ignore any global value set, such as the position of the parent object. This is useful for absolutely positioning objects on the screen, such as in this case.

        visual_particle_quota: 10,

This sets the maximum number of particles within the duration of any child emitters.

        texture: { image: 'pu_flare_12_256x256.png', address_mode: 'clamp' },

This configures what texture to use and the address mode for the texture. This field could just be a string such as `texture:'some_image.png'` if you don't need to set any other texture parameters.

        blend: 'add',

This configures the blend mode to apply to the texture when rendering. Useful values are 'add' and 'alpha_blend' though the complete list of blend modes is quite a bit more comprehensive.

        depth_write: false,
        depth_check: false,

This configures whether the depth buffer should be written and/or checked. If you don't know what the depth buffer is and whether you have one attached set this to false.

        default_particle_width: 50,
        default_particle_height: 50,

This configures the default width and height for any emitted particles. This can be overwritten by definitions in the emitter.

        emitter: [{
            type: 'point',
            emission_rate: 12,
            duration: 10,
            time_to_live: 4,
            velocity: 6,
            angle: 360,
        }],

This configures an emitter for the system. It is a point emitter and emits at a rate of 12 particles per second. The duration of the emitter before it resets is 10 seconds. Particles emitted will live for 4 seconds and have an initial velocity of 6. The angle that the particles are emitted at is anywhere within a 360 degree arc, which basically means any angle.

        affector: [{
            type: 'color',
            time_colour: [{time: 0, color: [0.8, 0, 0.6, 1.0]}, {time: 0.8, color: [0.5, 0, 0.2, 0.7]}, {time: 1, color:[0,0,0,0]}],
        },{
            type: 'vortex',
            rotation_axis: [0, 0, 1], 
            rotation_speed: { type: 'dyn_random', min: 5, max: 10 },
        }],

This defines two affectors which are applied to each particle in the system in the order listed. The first emitter affects the particle color over time. It starts as a purple color at time 0 (the start of the particle lifetime) and will gradually turn redder and become partially transparent at 0.8 of the particles lifetime. Then it will fade completely away by the end of the particle lifetime.
The second affector applies a vortex effect where it gives the particle a rotation about the Z-axis, the rotation speed varies randomly between 5 and 10 for each particle.

## Parameters
Many configuration values take configurable parameters, rather than a fixed value though that is naturally possible as well. Parameter types can be fixed, random, curved and oscillate. Curved and oscillate parameters vary with respect to time.
### Fixed Parameters
This is the default type. It can be directly used in a parameter or it can be specified as the 'value' attribute in a map. e.g. `"emission_rate": 100, or "emission_rate": { "type": "fixed", "value": 100 },`. These are equivalent.
### Random Parameters
These are specified using the 'dyn_random' tag and a pair of 'min'/'max' attributes. Default values are 0.1 and 1.0 respectively. e.g. `"emission_rate": { "type": "dyn_random", "min": 10, "max": 100 },`.
### Curved Parameters
These come in two different forms linear interpolation of segments, 'dyn_curved_linear' and spline interpolation of segments, 'dyn_curved_spline'. Interpolation is  time dependent, varying from 0.0 to 1.0 (the start and end lifetimes). Curved parameters expect an array of control points to interpolate across.
e.g. `"emission_rate": { "type": "dyn_curved_linear", "control_point": [[0,1],[0.5,0.7],[0.7,0]] }`
### Oscillate Parameters
These parameters are time varying and are specified with a type of 'dyn_oscillate'. Attributes that can be applied to oscillation are 'oscillate_type', 'oscillate_frequency', 'oscillate_phase', 'oscillate_base' and 'oscillate_amplitude'. The 'oscillate_type' can take values of 'sine' and 'square' specifying a sine and square wave respectively. 'oscillate_frequency' is the base frequency in Hertz. 'oscillate_phase' gives an amount to offset the waveform, in radians. 'oscillate_amplitude' is the height of the peak of the waveform. 'oscillate_base' is an offset applied to the amplitude. For a sine wave the basic equation is `base+amplitude*sin(2*pi*frequency*t + phase)`.
e.g. 
    `"emission_rate": {
    "type": "dyn_oscillate", 
    "oscillate_type": "sine", 
    "oscillate_frequency": 50, 
    "oscillate_phase": 3.1416,
    "oscillate_base": 1,
    "oscillate_amplitude": 20,
    },`

## Particle System Container
The holder for a set of Particle Systems is called the Particle System Container, it acts as the parent for all child Particle Systems/Techniques/Emitters and Affectors. You don't need to directly deal with this, unless you're looking into the systems code. It expects either a single particle system, a list of particle systems or either of the above wrapped in a 'systems' attribute. 

The particle system container only has the 'active_systems' attribute. This is a either a single string identifier or a list of identifiers of particle systems that are default active. If this attribute is not specified then all listed particle systems are active. This allows us to specify particle systems that might be emitted at a later time and thus be made active in that manner. `e.g. { "active_systems": ["ps1", "circle_portal"], }`

e.g. This is an example of a particle system definition.

	systems: {
		id: 'circle_portal',
		camera: { name: 'psc_cam', type: 'orthogonal', ortho_window: [0, 800, 0, 600] },
		scale_velocity: -10,
		scale_time: 2,
		technique: [{
			position: [400, 300],
			ignore_global_model: true,
			visual_particle_quota: 2000,
			texture: { image: 'pu_flare_12_256x256.png', address_mode: 'clamp' },
			blend: 'add',
			depth_write: false,
			depth_check: false,
			depth_func: 'always',
			default_particle_width: 10.6,
			default_particle_height: 10.6,
			renderer: {
				type: 'billboard',
			},
			emitter: [{
				type: 'circle',
				emission_rate: 300,
				duration: 10,
				time_to_live: {
					type: 'dyn_random',
					min: 2,
					max: 6,
				},
				velocity: 0.6,
				circle_radius: 50,
				direction: [0,0,1],
			}],
			affector: [{
				type: 'color',
				time_colour: [{
					time: 0, 
					color:[0,1,0,1]
				}, {
					time: 0.8, 
					color:[0,0,1,1]
				}, {
					time: 1, 
					color:[0,0,0,1]
				}],
			},{
				type: 'jet',
				acceleration: {
					type: 'dyn_random',
					min: 0.1,
					max: 1,
				},
			}],
		}],
	}

This is how the above renders: [Particle System Demo(1)](http://theargentlark.com/demo/particles1.mp4)

## Particle Systems
Particle systems have the following attributes.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| id/name   | Required | string | This is used to identify the particle system in the parent container. |
| technique | Required | list or map | This is either a singular technique or a list of techniques to use. |
| fast_forward | optional | A map consisting of the attributes 'time' and 'interval'. Both as floating point values. | This specifies how long the particle system should be run for before being displayed. This is useful in cases such as smoke from chimneys or fires which should be running for a bit before being show. i.e. it's unlikely the fire should spontaneously start. The 'time' attribute specifies how long to run for the interval parameter specifies how often the update should run. e.g. `{ time: 5.0, interval: 1.0 }` Run the update for 5 seconds before being show, updating every one second. |
| scale_time | optional | float | This parameter is applied to the cycle update time before being passed to any child techniques/emitters and affectors. A value of 2.0 will double the rate at which the entire particle system runs. |
| scale_velocity | optional | float | This parameter is applied to all particle velocities and is a multiplicative effect with the current particle velocity. Can be a negative value to force particles to be travel in the opposite direction. |
| scale | optional | list of 3 floats or single float value | This is a dimensions scaling value it acts to scale the dimensions of all particles in the system. |
| active_techniques | optional | string or list of strings | This parameter lists what techniques are considered active. If not given then all techniques are considered active. |

Inherited Attributes

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| camera    | optional | map    | This describes a Camera (i.e. Projection/View matrix) to apply to the system. The format will be described elsewhere in detail. The most useful variants are `camera: { name: 'psc_cam', lookat: { position:[0,0,-50], target:[0,0,0], up:[0,1,0] } },` and `camera: { name: 'psc_cam', type: 'orthogonal', ortho_window: [0, 800, 0, 600] }` |
| render_target | optional | map | tbd |
| lights | optional | map or list | tbd |

# Techniques
The following attributes apply to techniques.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| id/name   | optional | string | This is used to identify the particle system in the parent container. |
| default_particle_width | optional | float | Default particle width to use if none other is specified. Default value is 1.0. |
| default_particle_height | optional | float | Default particle width to use if none other is specified. Default value is 1.0. |
| default_particle_depth | optional | float | Default particle width to use if none other is specified. Default value is 1.0. |
| lod_index | optional | integer | Level of detail index. Used to specify a minimum level of detail for displayed textures. Currently not used. Default value is 0. |
| visual_particle_quota | required | integer | Specifies the maximum number of concurrent visual particles to be emitted over all emitters in this technique. |
| emitted_emitter_quota | optional | integer | Specifies the maximum number of concurrent emitted emitters that can exist in this technique. Default value is 50. |
| emitted_affector_quota | optional | integer | Specifies the maximum number of concurrent emitted affectors that can exist in this technique. Default value is 10. |
| emitted_system_quota | optional | integer | Specifies the maximum number of concurrent emitted particle systems that can exist in this technique. Default value is 10. |
| emitter | optional | map or list of maps | Defines all the emitters that are present in this technique. |
| affector | optional | map or list of maps | Defines all the affectors that are in this technique. |
| max_velocity | optional | float | specifies the maximum velocity that any emitted object (partices/emitters/affectors/systems) can obtain. If not specified then there is no limit. |
| active_emitters | optional | string or list of strings | This defines the list of emitters that are default active when the particle system is run. If this is not specified then all the emitters listed are assumed to be active as default. |
| active_affectors | optional | string or list of strings | This defines the list of affectors that are default active when the particle system is run. If this is not specified then all the affectors listed are assumed to be active as default. |
| renderer | optional | map | Currently unused. |

Inherited attributes:

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| texture/image | required | map or string | Describes the texture to be used. e.g. `image: "some_file.png"` The full texture format is described elsewhere. |
| color | optional | various | A default color value to apply. The format of the color field is described elsewhere. |
| position/translation | optional | List of three floats | Translation portion of the model matrix applied to all emitted objects of this technique. |
| blend | optional | string or list of strings | Blend mode to use for all visual particles emitted under this technique. The most useful blend modes are 'add' and 'alpha_blend'. Full documentation on blend parameters is available elsewhere. |
| blend_eq/blend_equation | optional | string | The blend equation to use. Valid values are `add`, `reverse_subtract` and `subtract`. |
| depth_check | optional | boolean | Enables depth checking for all emitted visual objects. |
| depth_write | optional | boolean | Enables depth write for all emitted visual objects. |
| depth_func | optional | string | Will be added in the future. |

## Emitters
List of emitter attributes:

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| id/name   | optional | string | This is used to identify the particle system in the parent container. |
| type      | required | string | This identifies the sub-type of emitter. Currently the following values are valid 'box', 'circle', 'point', 'line', 'sphere_surface'. May add at a future date 'mesh'. |
| emission_rate | optional | parameter | The rate in objects/second at which to create new emitted objects. The default value is 10. The number of created objects is capped by the value of the parent technique. |
| force_emission | optional | boolean | If set to true forces all the particles to be created at once. |
| time_to_live | optional | parameter | The time, in seconds, which the emitted objects should live for. The default is 10s. |
| velocity | optional | list of three floats | The initial rate at which emitted objects move. The default value is 10. |
| direction | optional | list of three floats | The initial direction in which the particle travels. The default value is to move in the positive Y direction (0,1,0). |
| position | optional | list of three floats | The initial position at which emitted objects start, relative to the emitter. The default value is 0,0,0. |
| orientation | optional | list of four elements (w,x,y,z) | A quaternion representing the initial orientation of the emitted object. The default value is [1,0,0,0] |
| orientation_start, orientation_end | optional | lists of four elements (w,x,y,z) | If both these attributes are present then the initial orientation of the emitted object is obtained by spherical linear interpolation (slerp) of a random value between the starting and the ending vectors. |
| color/colour | optional | Color | The starting color of the emitted object. |
| start_colour_range, end_colour_range | optional | Color | If both these attributes are present then the initial color is randomly chosen by seperately choosing a value between each of the separate color values. i.e. if start_color_range=[0.5, 0.0, 0.0, 1.0] and end_color_range=[1.0, 0.0, 0.0, 1.0] then the red component is randomly chosen between values 0.5 and 1.0. Future idea: These would be more useful in HSV format. |
| particle_width | optional | parameter | The initial width of the emitted particle. |
| particle_height | optional | parameter | The initial height of the emitted particle. |
| particle_depth | optional | parameter | The initial depth of the emitted particle. |
| emits_type | optional | string | The kind of object emitted by this emitter. Values are 'visual_particle', 'affector_particle' and 'system_particle'. The default value is 'visual_particle' |
| emits_name | optional | string | If we are emitting a particle system, emitter or affector then this specifies the name of the item which is emitted. This is not used for visual particles. |
| angle | optional | parameter | The initial angle at which emitted objects move, in the initial direction. Default is 20.0 |
| mass | optional | parameter | Arbitrary initial mass of the particle. Default value is 1.0 |
| duration | optional | parameter | Default duration of the emitter, in seconds. |
| repeat_delay | optional | parameter | Delay in seconds before the emitter starts again. |

Line emitter specific attributes. Particles positions are chosen randomly along the line.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| max_deviation | optional | float | tbd |
| min_increment | optional | float | tbd |
| max_increment | optional | float | tbd |

Circle emitter specific attributes. Circle positions are chosen around the circle specified.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| circle_radius | required | parameter | The radius of the circle that particles are emitted from. |
| circle_step | optional | float | Emitted objects are, by default, emitted in increments of circle_step around the radius of the circle. The default value is 0.1. |
| circle_angle | optional | float | An initial phase angle for choosing the initial position of particles. The default value is 0. |
| emit_random | optional | boolean | If this attribute is set to true objects will be emitted at random positions around the radius of the circle. If set false particles are emitted in a step fashion. The default value is true. |

Box emitter specific attributes. Emitted object positions are chosen within the given box.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| box_width | optional | float  | The width of the box. Default value is 100.0. |
| box_height | optional | float  | The height of the box. Default value is 100.0. |
| box_depth | optional | float  | The depth of the box. Default value is 100.0. |

Sphere surface specific attributes. Emitted object positions are randomly chosen on the surface of the given sphere.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| radius    | optional | float  | The radius of the sphere. Default value is 1.0. |


## Affectors
After a particle has been emitted it generally carries on in the direction which was initially specified. No other parameters change over time. This is where affectors come in. They're able to alter the current attributes of any emitted object generally in a manner that varies with time.

List of affector attributes

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| type      | required | string | The type of the affector. Current accepted values are 'color', 'jet', 'vortex', 'gravity', 'scale', 'particle_follower', 'align', 'randomizer', 'sine_force', 'path_follower', 'black_hole' and 'flock_centering'. |
| enabled   | optional | boolean | Enable/disable control for this affector. The default state is enabled. |
| mass_affector | optional | float | The mass value of the affector, used by some affectors. |
| position | optional | list of 3 floats | Relative position of the affector. |
| exclude_emitters | optional | string or list of strings | A list of emitters or single emitted that this affector will not apply to objects generated from. |

### Time Color Affector
The time color affector effects the color of the emitted object over time, as given by the following attributes.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| colour_operation | optional | string | Valid values are 'multiply' and 'set'. For a 'set' operation the color value is unconditionally applied at the given times. For the 'multiply' operation the initial color is multipled by the given color at the appropriate time. The default value is 'set'. |
| time_color | required | list of time/color values | Each element of the list must be a map consisting of 'time' and 'color' attributes. e.g. `time_color:[{time:0,color:[1,0,0,1]},{time:0.5,color:[0,1,0,1]},{time:1.0,color:[0,1,0,0]}]`. The time elements specify a value in the range 0 to 1. 0 being the initial time of particle creation, 1 being the end duration of the particle. |

### Jet Affector
The jet affector changes particle acceleration.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| acceleration | optional | parameter | The new acceleration to apply to the particle. The default value is 1.0 |

### Scale Affector
Applies scaling to the emitted object dimensions.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| scale_x   | optional | parameter | The new X scale to apply to the particle dimensions. |
| scale_y   | optional | parameter | The new Y scale to apply to the particle dimensions. |
| scale_z   | optional | parameter | The new Z scale to apply to the particle dimensions. |
| scale_xyz | optional | parameter | The new X/Y/Z scales to apply. In this case the scales are the same. |
| since_system_start | optional | boolean | If this value is true then the value of the scale is computed based on the start time of the system rather than the emitted object lifetime. The default value is false. |

### Vortex Affector
Applies a rotation effect to the emitted object, the rotation is relative to the objects initial position.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| rotation_speed | optional | parameter | The speed of rotation to apply. The default value is 1.0. |
| rotation_axis | optional | quaternion (w,x,y,z) | The axis around which rotation occurs. This parameter is specified by a quaternion. The default value is (1,0,0,0). |

### Gravity Affector
Applies a gravity effect to the emitted objects. Takes into account the emitted object mass and the affector mass. Applies a standard gravitational formula `gravity * m1 * m2 / sqr(r)`, where m1 and m2 are the mass of the emitted object and the affector. r is the distance between the object and the affector and gravity is the supplied value.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| gravity   | optional | parameter | The gravitational value to apply. |

### Particle Follower Affector
Attempts to keep the next particle within the distance limits given.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| min_distance | optional | float | The minimum distance limit for following particles. The default value is 1.0. |
| max_distance | optional | float | The maximum distance limit for following particles. The default value is the maximum float value. |

### Align Affector
Aligns the current object with the previous particles orientation.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| resize    | optional | boolean | If set to true it resizes the dimensions of the current object based on the normalized distance to the previous object. |

### Flock Centering Affector
Calculates an average based on all currently emitted objects positions and adjust the direction of each individual object based on distance from the average. There are no additional attributes for this affector.

### Black Hole Affector
Calculates the normalized length between the affector position and emitted object position. If the length is greater than the velocity the particle is destroyed. If the particle isn't destroyed the particle position is adjusted by the current velocity in the affector divided by the normalized length.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| velocity  | optional | float | The initial velocity to apply to emitted objects. |
| acceleration | optional | float | The acceleration value is added to the velocity at each time step. |

### Randomiser Affector
An affector that can effect either position or direction of emitted objects, in a random fashion.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| time_step | optional | float | This is the number of seconds that must pass between updates. The default value is 0. |
| use_direction | optional | bool | If this is set to true a new random direction for the particle within the given bounds is chosen. If this is set to false a new position for the particle is chosen. |
| max_deviation_x | optional | float | The maximum deviation from the current x value (either position or direction). The value is chosen in either a positive max_deviation_x or negative max_deviation_x. Default value is 0. |
| max_deviation_y | optional | float | The maximum deviation from the current y value (either position or direction). The value is chosen in either a positive max_deviation_y or negative max_deviation_y. Default value is 0. |
| max_deviation_z | optional | float | The maximum deviation from the current z value (either position or direction). The value is chosen in either a positive max_deviation_z or negative max_deviation_z. Default value is 0. |

### Sine Force Affector
Applies a force to the particle, the force varying in as a sinusoid.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| min_frequency/max_frequency | optional | float/float | If both these values are equal this is the frequency value of the sine wave. If these are different then the frequency value is chosen randomly between these two values. |
| force_application | optional | string | Can be a string value of 'average' or 'add'. In add mode the force is added to the direction vector. In average mode the force vector is averaged with the direction, this result is used as a new direction vector. The default applcation is 'add'. |
| force_vector | optional | vector of 3 floats | This is the force vector to be applied. This is multiplied by the calculated sine value. |

### Path Follower Affector
This affector modifies the position of emitted objects so that they follow the given path over the lifetime of the object. The path is a set of points to follow, which are interpreted as a [cubic hermite spline](http://en.wikipedia.org/wiki/Cubic_Hermite_spline). Technically it uses a Catmull-Rom approach to interpolation.

| Attribute | Optional | Type   | Description |
| --------- | -------- | ------ | ----------- |
| path      | required | list of points | The points are interpreted as a spline, the particle position is set by moving them along the path in a time varying manner. |