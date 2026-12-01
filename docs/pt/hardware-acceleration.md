Você pode usar aceleração de hardware com perfis de stream ffmpeg personalizados. Isso requer mapear seu hardware para o contêiner e configurar um perfil de stream ffmpeg personalizado.

## Mapeando Hardware
=== "NVIDIA"
    - Instale o [NVIDIA Container toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
    - Adicione uma seção deploy ao seu docker-compose.yml
	??? example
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
    - Adicione uma seção devices ao seu docker-compose.yml
	??? example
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
    - Instale o plugin NVIDIA Driver Package dos apps da comunidade se ainda não estiver instalado
    - Edite o contêiner docker do Dispatcharr no Unraid
        - Ative Advanced View
        - Vá para Extra Parameters
            - Adicione `--runtime=nvidia`
        - Role para baixo e clique em "Add another Path, Port, Variable, Label or Device"
		    - Config Type: Variable
		    - Name: `NVIDIA_VISIBLE_DEVICES`
			- Key: `NVIDIA_VISIBLE_DEVICES`
			- Value: `all`
		- Clique em Save
		- Clique novamente em "Add another Path, Port, Variable, Label or Device"
		    - Config Type: Variable
		    - Name: `NVIDIA_DRIVER_CAPABILITIES`
			- Key: `NVIDIA_DRIVER_CAPABILITIES`
			- Value: `all`
		- Clique em Save

=== "Intel (Unraid)"
    - Edite o contêiner docker do Dispatcharr no Unraid
	- Role para baixo e clique em "Add another Path, Port, Variable, Label or Device"
		- Config Type: Device
		- Name: `/dev/dri`
		- Key: `/dev/dri`
		- Description: `Intel GPU`
    - Clique em Save
	
## Perfis de Stream Personalizados
- Abra o Dispatcharr
- Navegue até Settings > Add Stream Profile
    - Dê o nome que quiser
	- Command `ffmpeg`
    - Os parâmetros variarão com base no tipo de hardware e nas necessidades de streaming
	    - Consulte a [documentação do ffmpeg](https://ffmpeg.org/ffmpeg.html) para mais informações
	- Visite nosso [discord](https://discord.gg/Sp45V5BcxU) para mais parâmetros ffmpeg enviados por usuários
	=== "NVIDIA"
	    !!! example
	        - Parameters: `-user_agent {userAgent} -hwaccel cuda -i {streamUrl} -c:v h264_nvenc -c:a copy -f mpegts pipe:1`
	
	=== "Intel VAAPI"
		!!! example
		    - Parameters: `-user_agent {userAgent} -hwaccel vaapi -hwaccel_output_format vaapi -hwaccel_device /dev/dri/renderD128 -i {streamUrl} -c:a aac -c:v h264_vaapi -f mpegts pipe:1`
		
    === "Intel QSV"
		!!! example
		    - Parameters: `-hwaccel qsv -user_agent {userAgent} -i {streamUrl} -c:v h264_qsv -c:a aac -f mpegts pipe:1`

