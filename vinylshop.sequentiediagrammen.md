# Vinylshop Sequentiediagrammen

## 1. Alle Genres ophalen

```mermaid
sequenceDiagram
    actor User
    participant GenreController
    participant GenreService
    participant GenreRepository
    participant GenreMapper

    User->>GenreController: GET /genres
    GenreController->>GenreService: getAllGenres()
    GenreService->>GenreRepository: findAll()
    GenreRepository-->>GenreService: List<GenreEntity>
    GenreService->>GenreMapper: fromEntityListToDtoList(genres)
    GenreMapper-->>GenreService: List<GenreDto>
    GenreService-->>GenreController: List<GenreDto>
    GenreController-->>User: 200 OK + List<GenreDto>
```

## 2. Nieuwe Stock maken voor specifiek Album

```mermaid
sequenceDiagram
    actor User
    participant StockController
    participant StockService
    participant AlbumRepository
    participant StockRepository
    participant StockMapper

    User->>StockController: POST /albums/{albumId}/stocks
    StockController->>StockService: createStockForAlbum(albumId, stockInputDto)
    StockService->>AlbumRepository: findById(albumId)
    AlbumRepository-->>StockService: AlbumEntity
    StockService->>StockMapper: fromDtoToEntity(stockInputDto)
    StockMapper-->>StockService: StockEntity
    StockService->>StockService: stock.setAlbum(album)
    StockService->>StockRepository: save(stock)
    StockRepository-->>StockService: saved StockEntity
    StockService->>StockMapper: fromEntityToDto(savedStock)
    StockMapper-->>StockService: StockDto
    StockService-->>StockController: StockDto
    StockController-->>User: 201 Created + StockDto
```

## 3. Alle Artists van specifiek Album ophalen

```mermaid
sequenceDiagram
    actor User
    participant AlbumController
    participant AlbumService
    participant AlbumRepository
    participant ArtistMapper

    User->>AlbumController: GET /albums/{albumId}/artists
    AlbumController->>AlbumService: getArtistsByAlbumId(albumId)
    AlbumService->>AlbumRepository: findById(albumId)
    AlbumRepository-->>AlbumService: AlbumEntity
    AlbumService->>AlbumService: album.getArtists()
    AlbumService->>ArtistMapper: fromEntityListToDtoList(artists)
    ArtistMapper-->>AlbumService: List<ArtistDto>
    AlbumService-->>AlbumController: List<ArtistDto>
    AlbumController-->>User: 200 OK + List<ArtistDto>
```