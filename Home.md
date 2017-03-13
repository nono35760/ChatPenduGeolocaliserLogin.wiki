Welcome to the ChatPenduGeolocaliserLogin wiki!
-- phpMyAdmin SQL Dump
-- version 4.5.4.1
-- http://www.phpmyadmin.net
--
-- Client :  localhost
-- Généré le :  Lun 13 Mars 2017 à 10:58
-- Version du serveur :  5.7.11
-- Version de PHP :  5.6.18

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Base de données :  `formation`
--

-- --------------------------------------------------------

--
-- Structure de la table `messagerie`
--

CREATE TABLE `messagerie` (
  `auteur` varchar(50) NOT NULL,
  `message` varchar(500) NOT NULL,
  `date` varchar(50) NOT NULL,
  `id` int(8) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `messagerie`
--

INSERT INTO `messagerie` (`auteur`, `message`, `date`, `id`) VALUES
('test', 'z', '21/02/2017 14:40', 0),
('test', 'z', '21/02/2017 14:40', 0),
('test', 'zzzz', '21/02/2017 15:29', 0),
('test', 's', '21/02/2017 15:49', 0),
('logan', 'hello ma couille', '21/02/2017 15:50', 0),
('test', 'omg', '22/02/2017 16:13', 0),
('test', 'rrrrrr', '22/02/2017 16:14', 0),
('test', 'aaaaaaaaaa', '22/02/2017 16:16', 0),
('test', 'ttttt', '22/02/2017 16:28', 0),
('test', 'a', '22/02/2017 16:40', 0),
('test', 'd', '22/02/2017 16:40', 0),
('test', 'z', '22/02/2017 16:40', 0),
('test', 'z', '22/02/2017 16:52', 0),
('test', 'z', '22/02/2017 16:52', 0),
('test', 'z', '22/02/2017 16:52', 0),
('test', 'aaaaaaaaaaaaaaaaa', '22/02/2017 16:54', 0),
('test', 'aaaaaaaaaaaaaaaaa', '22/02/2017 16:54', 0),
('test', 'aaaaaaaaaaaaaaaaa', '22/02/2017 16:54', 0),
('test', 'bbbbbbbbbbbb', '22/02/2017 16:55', 0),
('test', 'bbbbbbbbbbbb', '22/02/2017 16:55', 0),
('test', 'cccccccc', '22/02/2017 16:56', 0),
('test', 'dddddddddddd', '22/02/2017 16:56', 0),
('test', 'dddddddddddd', '22/02/2017 16:56', 0),
('test', 'dddddddddddd', '22/02/2017 16:56', 0),
('test', 'dddddddddddd', '22/02/2017 16:56', 0),
('test', 'dddddddddddd', '22/02/2017 16:56', 0),
('Tout se passe bien', 'Serveur Test', '23/02/2017 15:47', 0),
('Tout se passe bien', 'Serveur Test', '23/02/2017 15:47', 0);

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

-- phpMyAdmin SQL Dump
-- version 4.5.4.1
-- http://www.phpmyadmin.net
--
-- Client :  localhost
-- Généré le :  Lun 13 Mars 2017 à 10:58
-- Version du serveur :  5.7.11
-- Version de PHP :  5.6.18

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Base de données :  `formation`
--

-- --------------------------------------------------------

--
-- Structure de la table `utilisateur`
--

CREATE TABLE `utilisateur` (
  `nom` varchar(50) NOT NULL,
  `login` varchar(50) NOT NULL,
  `password` varchar(50) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Contenu de la table `utilisateur`
--

INSERT INTO `utilisateur` (`nom`, `login`, `password`) VALUES
('toto', 'logan', 'azerty'),
('test', 'test', 'test'),
('random', 'random', 'random'),
('random', 'random', 'random'),
('random', 'random', 'rambo'),
('random', 'random', 'rambo'),
('toto', 'toto', 'toto');

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

