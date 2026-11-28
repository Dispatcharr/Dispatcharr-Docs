Puedes usar la aceleración por hardware con perfiles de stream personalizados de ffmpeg. Para ello, asigna el hardware al contenedor y configura un perfil de stream personalizado de ffmpeg.

## Mapear hardware { #mapping-hardware }
=== "NVIDIA"
    - Instala el [NVIDIA Container toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
    - Agrega una sección deploy a tu docker-compose.yml
	??? example "Ejemplo"
	    ```yaml
		services:
		  dispatcharr:
			# build:
			#   context: .
			#   dockerfile: Dockerfile
			image: ghcr.io/dispatcharr/dispatcharr:latest
			container_name: dispatcharr
			ports:
			  - 9191:9191
			volumes:
			  - dispatcharr_data:/data
			environment:
			  - DISPATCHARR_ENV=aio
			  - REDIS_HOST=localhost
			  - CELERY_BROKER_URL=redis://localhost:6379/0
			deploy:
			  resources:
				reservations:
				  devices:
					- driver: nvidia
					  count: all
					  capabilities: [gpu]
		volumes:
		  dispatcharr_data:
		```

=== "Intel"
    - Agrega una sección devices a tu docker-compose.yml
	??? example "Ejemplo"
	    ```yaml
		services:
		  dispatcharr:
			# build:
			#   context: .
			#   dockerfile: Dockerfile
			image: ghcr.io/dispatcharr/dispatcharr:latest
			container_name: dispatcharr
			ports:
			  - 9191:9191
			volumes:
			  - dispatcharr_data:/data
			environment:
			  - DISPATCHARR_ENV=aio
			  - REDIS_HOST=localhost
			  - CELERY_BROKER_URL=redis://localhost:6379/0
			devices:
			  - /dev/dri:/dev/dri

		volumes:
		  dispatcharr_data:
		```

=== "NVIDIA (Unraid)"
    - Instala el plugin NVIDIA Driver Package desde community apps si aún no está instalado
    - Edita el contenedor Docker de Dispatcharr en Unraid
        - Activa Advanced View
        - Ve a Extra Parameters
            - Agrega `--runtime=nvidia`
        - Baja y haz clic en "Add another Path, Port, Variable, Label or Device"
		    - Config Type: Variable
		    - Name: `NVIDIA_VISIBLE_DEVICES`
			- Key: `NVIDIA_VISIBLE_DEVICES`
			- Value: `all`
		- Haz clic en Save
		- De nuevo haz clic en "Add another Path, Port, Variable, Label or Device"
		    - Config Type: Variable
		    - Name: `NVIDIA_DRIVER_CAPABILITIES`
			- Key: `NVIDIA_DRIVER_CAPABILITIES`
			- Value: `all`
		- Haz clic en Save

=== "Intel (Unraid)"
    - Edita el contenedor Docker de Dispatcharr en Unraid
	- Baja y haz clic en "Add another Path, Port, Variable, Label or Device"
		- Config Type: Device
		- Name: `/dev/dri`
		- Key: `/dev/dri`
		- Description: `Intel GPU`
    - Haz clic en Save

## Perfiles de stream personalizados { #custom-stream-profiles }
- Abre Dispatcharr
- Ve a Settings > Add Stream Profile
    - Dale el nombre que prefieras
	- Command `ffmpeg`
    - Parameters variará según tu tipo de hardware y tus necesidades de streaming
	    - Consulta [ffmpeg docs](https://ffmpeg.org/ffmpeg.html) para más información
	- Visita nuestro [discord](https://discord.gg/Sp45V5BcxU) para ver más parámetros ffmpeg enviados por usuarios
	=== "NVIDIA"
	    !!! example "Ejemplo"
	        - Parameters: `-user_agent {userAgent} -hwaccel cuda -i {streamUrl} -c:v h264_nvenc -c:a copy -f mpegts pipe:1`

	=== "Intel VAAPI"
		!!! example "Ejemplo"
		    - Parameters: `-user_agent {userAgent} -hwaccel vaapi -hwaccel_output_format vaapi -hwaccel_device /dev/dri/renderD128 -i {streamUrl} -c:a aac -c:v h264_vaapi -f mpegts pipe:1`

    === "Intel QSV"
		!!! example "Ejemplo"
		    - Parameters: `-hwaccel qsv -user_agent {userAgent} -i {streamUrl} -c:v h264_qsv -c:a aac -f mpegts pipe:1`
