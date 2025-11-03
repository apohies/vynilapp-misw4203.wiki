# Diseño arquitectónico

## Modelo de dominio
<img width="761" height="511" alt="Modelo de dominio drawio" src="https://github.com/user-attachments/assets/67b626d8-8665-47e8-b4a9-b2af39d6f69f" />

## Diagrama de componentes

<img width="851" height="201" alt="VinylAppComponent drawio" src="https://github.com/user-attachments/assets/3a9a3ceb-62b4-415a-ab86-d267e9e2ecbc" />

## Diagrama de despliegue
<img width="1031" height="242" alt="VinylApp Deployment Diagram drawio" src="https://github.com/user-attachments/assets/ed502f13-6944-469f-a187-04183c872b16" />

## Distribución general del código
<img width="1221" height="818" alt="image" src="https://github.com/user-attachments/assets/aca51631-4198-4f18-9963-ec9d8f376165" />

## Diagrama de clases
<img width="1681" height="1681" alt="Class Diagram VinylApp drawio" src="https://github.com/user-attachments/assets/e24de3da-f119-457c-95b9-2277b8ebb5ff" />

## Diagrama de estructura del repositorio
```
com/uniandes/vynilapp
├── model
│   ├── Artist.kt
│   ├── ArtistAlbum.kt
│   ├── Collector.kt
│   ├── PerformerPrizes.kt
│   ├── dto
│   │   ├── ArtistDto.kt
│   │   ├── ArtistAlbumDto.kt
│   │   ├── CollectorDto.kt
│   │   └── PerformerPrizesDto.kt
│   ├── network
│   │   └── ApiService.kt
│   ├── repository
│   │   ├── AlbumRepository.kt
│   │   └── ArtistRepository.kt
│   └── services
│       ├── AlbumServiceAdapter.kt
│       └── ArtistServiceAdapter.kt
│
├── viewModels
│   ├── albums
│   │   ├── AlbumViewModel.kt
|   |   └── (other album-related VM files)
│   ├── collectors
│   │   ├── CollectorViewModel.kt
|   |   └── (other album-related VM files)
│   └── artists
│       ├── ArtistViewModel.kt        
│       └── (other artist-related VM files)
│
└── views
    ├── ArtistActivity.kt           
    ├── AlbumDetailActivity.kt
    ├── MainActivity.kt
    └── (other UI composables / screens)
```
